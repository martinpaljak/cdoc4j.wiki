# CDOC

Small library for creating CDOC 1.0 files with Elliptic Curve support ("CDOC 1.1?").

Usage:

```java
// Where to write the output
File output = File.createTempFile("foobar", null);
// Which files to encrypt
List<File> files = new ArrayList<>();
files.add(new File("/some/file"));
files.add(new File("/some/other/file"));

// To whom to encrypt
List<X509Certificate> recipients = new ArrayList<>();
recipients.add();

// Actually encrypt
CDOC.encrypt(output, files, recipients);
```

Supported formats:
- CDOC 1.0 (AES-128 CBC, RSA recipients only, XML base64 container)
- CDOC 1.1 (AES-256 GCM, RSA and ECC recipients, XML base64 container)
- CDOC 2.0 (AES-256 GCM, RSA and ECC recipients, ZIP container)
