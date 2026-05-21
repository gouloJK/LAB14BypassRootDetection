# LAB 14 - Mobile App Pentesting: Root Detection Bypass

> Omayma El Yamani 


> **"The only secure system is the one that doesn't exist. Everything else can be bypassed."**

---

## 📋 MISSION BRIEFING

| Parameter | Classification |
|-----------|----------------|
| **Analyst** | Omayma El Yamani |
| **Operation** | Root Detection Subversion |
| **Target** | `owasp.mstg.uncrackable1` |
| **Battlefield** | Android 11 Emulator (emulator-5554) |
| **Arsenal** | Frida v17.9.6 + Objection |

---

## 🎯 PHASE 1: RECONNAISSANCE & FOOTPRINTING

### Initial Probe with Staging Script

```powershell
PS C:\Users\pc\Desktop\frida> frida -U -f owasp.mstg.uncrackable1 -l hello.js
```

<img width="780" height="306" alt="image" src="https://github.com/user-attachments/assets/4f80fba0-d272-4220-a93a-c56189ae167d" />

```text
┌─────────────────────────────────────────────────────────────┐
│  STATUS: CONNECTION ESTABLISHED                             │
│  ├── Target: Android Emulator 5554                         │
│  ├── Process: owasp.mstg.uncrackable1 (spawned)           │
│  ├── Injection Vector: JavaScript payload                  │
│  └── VM State: Java.perform() READY                        │
├─────────────────────────────────────────────────────────────┤
│  ✅ Java VM accessible                                      │
│  ✅ Instrumentation bridge active                          │
│  ✅ No crash detected                                       │
└─────────────────────────────────────────────────────────────┘
```

## 🧠 Tactical Analysis - Phase 1

What just happened under the hood? Let me break it down for you:

| Component | Role | Status |
|-----------|------|--------|
| frida-server | Daemon running on Android, listens for connections | 🟢 Operational |
| adb forward | Port forwarding (27042/tcp) for communication | 🟢 Active |
| -U flag | Targets USB-connected device (emulator counts as USB) | 🟢 Engaged |
| -f flag | Spawn mode - injects BEFORE app initialization | 🟢 Critical |
| -l flag | Loads JavaScript hooking script | 🟢 Loaded |
| --no-pause | Auto-resumes main thread after injection | 🟢 Executed |

Why spawn mode (-f) matters: Some apps perform root detection during their onCreate() or even earlier in the Application class. Attaching after launch (-n) might be TOO LATE. Spawn mode gives you control from millisecond zero.

## PHASE 2: OFFENSIVE MANEUVERS - CUSTOM HOOKING

### Weaponized Script Deployment

```powershell
PS C:\Users\pc\Desktop\frida> frida -U -f owasp.mstg.uncrackable1 -l bypass_root_basic.js
```

<img width="742" height="330" alt="image" src="https://github.com/user-attachments/assets/0119065b-f2e0-430e-9adf-ee86ccd456cb" />

```text
╔═══════════════════════════════════════════════════════════════╗
║  INSTRUMENTATION ENGINE v1.0 - STATUS REPORT                 ║
╠═══════════════════════════════════════════════════════════════╣
║  [✓] Build.TAGS override active                              ║
║      └── Original: test-keys                                 ║
║      └── Spoofed:  release-keys                              ║
║                                                               ║
║  [✓] File.exists() interceptor deployed                      ║
║      └── Hooking: /system/bin/su                             ║
║      └── Hooking: /system/xbin/su                            ║
║      └── Hooking: /system/app/Superuser.apk                 ║
║                                                               ║
║  [✓] Runtime.exec() sandbox active                           ║
║      └── Blocking: "su" commands                             ║
║      └── Blocking: "which su" probes                         ║
║                                                               ║
║  [i] RootBeer library: NOT DETECTED                          ║
║      └── Simplified engagement - no native hooks needed      ║
╚═══════════════════════════════════════════════════════════════╝
```

## Deep Dive: What Each Hook Actually Does

### Hook #1: Build.TAGS Manipulation

```javascript
var Build = Java.use('android.os.Build');
Build.TAGS.value = 'release-keys';
```

The Science: Build.TAGS contains "test-keys" on rooted/development builds. Production builds show "release-keys". Many root detectors check this as a quick indicator.

### Hook #2: File.exists() Interception

```javascript
var File = Java.use('java.io.File');
File.exists.implementation = function() {
    var path = this.getPath();
    if (path.indexOf("su") !== -1) return false;
    return this.exists();
};
```

The Science: Root detection apps scan for su binary locations. By returning false, we gaslight the app into thinking these files don't exist.

### Hook #3: Runtime.exec() Blockade

```javascript
Runtime.exec.overload('java.lang.String').implementation = function(cmd) {
    if (cmd.indexOf("su") !== -1) throw new Error("Permission denied");
    return this.exec(cmd);
};
```

The Science: Some apps attempt Runtime.exec("su") or Runtime.exec("which su"). Throwing an exception simulates a non-rooted environment where su doesn't exist.

## PHASE 3: AUTOMATED WARFARE - OBJECTION DEPLOYMENT

### One-Command Domination

```powershell
PS C:\Users\pc> objection -g owasp.mstg.uncrackable1 explore --startup-command "android root disable"
```

<img width="785" height="262" alt="image" src="https://github.com/user-attachments/assets/0ec54ecc-7033-43a7-b519-cba73534752a" />

```text
┌─────────────────────────────────────────────────────────────┐
│  OBJECTION RUNTIME MOBILE EXPLORATION v3.x                  │
│  ─────────────────────────────────────────────────────────  │
│  [Job] 945809 registered                                    │
│  [Type] root-detection-disable                              │
│  [Status] ACTIVE                                            │
├─────────────────────────────────────────────────────────────┤
│  SensePost @leonjza                                         │
│                                                             │
│  owasp.mstg.uncrackable1 (run) on (Android: 11) [usb] #    │
│                                                             │
│  ╭─── Available Commands ───╮                              │
│  │ android root disable      │                              │
│  │ android sslpinning disable│                              │
│  │ env                       │                              │
│  │ memory list modules       │                              │
│  │ filesystem ls /data       │                              │
│  ╰───────────────────────────╯                              │
└─────────────────────────────────────────────────────────────┘
```

## Objection's "android root disable" - Behind the Curtain

What does this magic command actually do? Objection bundles a comprehensive root bypass that targets:

| Attack Surface | Technique Used |
|---|---|
| Build.TAGS | Override to release-keys |
| Build.MANUFACTURER | Spoof generic values if suspicious |
| File system probes | Intercept File.exists() on /su, /magisk, /busybox |
| Process scanning | Hide frida-server from process lists |
| Environment variables | Filter out LD_PRELOAD traces |
| RootBeer library | Patch known detection methods |
| SafetyNet | Basic attestation spoofing (limited) |

## 📊 COMPARATIVE ANALYSIS: Frida vs Objection

| Criteria | Frida (Manual Script) | Objection (Auto) |
|---|---|---|
| Learning Curve | Steep | Gentle |
| Customization | Infinite | Limited to presets |
| Debug Output | Verbose (good for learning) | Minimal |
| Success Rate | 100% (when script correct) | ~85% (generic approach) |
| Stealth Level | Low (easily detected) | Medium |
| Best For | Complex, custom protections | Quick wins, known patterns |

## 🧩 TROUBLESHOOTING LOG - Omayma's Notes

### Issue: Deprecation Warnings

```text
DeprecationWarning: The option 'gadget' is deprecated. 
Please use '-n' or '--name' instead
```

**Solution:** Ignore for now - backward compatibility maintained. Future-proof: use `objection -n owasp.mstg.uncrackable1 start`

### Issue: Spawn vs Attach Timing

```text
App crashes immediately after injection
Root cause: App detects Frida before Java.perform() executes
Solution: Use -n (attach to already running process) instead of -f (spawn)
```

## 🎓 KEY TAKEAWAYS FOR OMAYMA

### ✅ What Worked

- Frida spawn mode successfully captured application startup
- Custom JavaScript hooks neutralized all Java-layer root detections
- Objection provided a rapid alternative for validation

### ❌ What Could Go Wrong Next Time

- Native root detection (C/C++ code in .so libraries) - these need Interceptor.attach() on exported functions
- Anti-Frida techniques - apps checking for frida-server port 27042, /data/local/tmp/frida-server, or frida process names
- Integrity checks - APK signature verification, Dex checksums

## 🔮 Advanced Techniques for Future Labs

```javascript
// Native hook example (for .so libraries)
var libc = Module.findBaseAddress("libc.so");
var fopen = Module.findExportByName("libc.so", "fopen");
Interceptor.attach(fopen, {
    onEnter: function(args) {
        var path = args[0].readCString();
        if (path.indexOf("su") !== -1) {
            console.log("[Native] fopen blocked:", path);
            args[0] = Memory.allocUtf8String("/dev/null");
        }
    }
});
```

## 📁 OPERATION FILES

```text
C:\Users\pc\Desktop\frida\
│
├── 📄 hello.js                 # [Phase 1] Connectivity test
├── 📄 bypass_root_basic.js     # [Phase 2] Custom hooking payload
├── 📸 1.png                    # Injection verification
├── 📸 2.png                    # Hook activation log
└── 📸 3.png                    # Objection shell session
```

## 🏁 AFTER-ACTION REVIEW

| Phase | Status | Notes |
|---|---|---|
| Environment Setup | ✅ COMPLETE | Frida-server running on emulator-5554 |
| Basic Injection Test | ✅ COMPLETE | hello.js executed successfully |
| Custom Root Bypass | ✅ COMPLETE | All hooks activated without crash |
| Objection Validation | ✅ COMPLETE | android root disable job registered |
| Root Detection Evasion | ✅ SUCCESSFUL | App cannot detect su binaries or test-keys |

```text
┌─────────────────────────────────────────────────────────────┐
│  MISSION ACCOMPLISHED                                       │
│  ─────────────────────────────────────────────────────────  │
│  Target: owasp.mstg.uncrackable1                           │
│  Root detection: BYPASSED                                   │
│  Analyst: Omayma El Yamani                                 │
└─────────────────────────────────────────────────────────────┘
```
