# UnCrackable Level 2 — Native Library Reverse Engineering


## What's this about?

UnCrackable Level 2 is a deliberately vulnerable Android app from the OWASP Mobile Security Testing Guide. Unlike a typical crackme, the validation logic isn't in Java — it's buried inside a native library loaded at runtime via JNI. The Java side is just a thin wrapper.

This writeup walks through recovering the hidden secret without ever running the correct input.

---

## Walkthrough

### 1. Install the app

```bash
adb install UnCrackable-Level2.apk
```

<img width="929" height="786" alt="image" src="https://github.com/user-attachments/assets/447e5dfb-039c-451d-9f1b-981eedcc7fc7" />

> **Heads up:** The app checks for root on startup and exits immediately if it finds it. Run it on a clean emulator or patch the root detection out before going further.

---




### 3. Follow the trail into `CodeCheck`

```java
public class CodeCheck {
    static {
        System.loadLibrary("foo"); // loads libfoo.so at runtime
    }

    private native boolean bar(byte[] bArr);

    public boolean a(String str) {
        return bar(str.getBytes());
    }
}
```

Two things stand out:

- `System.loadLibrary("foo")` pulls in `libfoo.so` from the APK's `lib/` folder.
- `bar()` is declared `native` — its body doesn't exist in Java. It's implemented in C inside the library.

The real logic is one layer deeper.

---

### 4. Extract the native library

```bash
unzip UnCrackable-Level2.apk -d uncrackable_l2
ls uncrackable_l2/lib/
```


---

### 5. Load into Ghidra and analyze

```
ghidraRun
```

Create a new project, import `libfoo.so`, and let the auto-analysis run. Once it finishes, search the symbol table for the JNI function that backs `bar()`. JNI functions follow a predictable naming convention:



### 6. Read the decompiled output
<img width="1692" height="632" alt="image" src="https://github.com/user-attachments/assets/11761608-94ce-42e5-8e06-3aaab79b8924" />


Ghidra reconstructs something close to the original C:

```c
strncpy(local_30, "Thanks for all the fish", 0x18);
// ...
if (strncmp(s1, local_34, 0x17) == 0) {
    // returns true → success
}
```

The secret string is copied into a local buffer, then compared against the user's input using `strncmp`. No obfuscation, no encoding — it's sitting there in plaintext.

---

## Result

```
Thanks for all the fish
---

## Key takeaway

Moving validation into native code raises the bar slightly — you need to deal with a compiled binary instead of readable Java bytecode. But Ghidra's decompiler often reduces that gap to almost nothing. If the secret is stored as a plaintext string and compared with `strncmp`, it's recoverable in minutes regardless of which layer it lives in.

Real protection requires the comparison logic itself to be non-trivial: key derivation, cryptographic verification, or at minimum some form of string obfuscation. A raw `strncmp` against a literal is security theater.
