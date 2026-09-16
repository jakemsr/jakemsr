# Hi, I'm Jacob Meuser

I'm a software engineer with a background spanning Unix systems development, web applications, and running my own businesses.

I began building websites in 1999 while co-founding an online business, eventually running its Internet infrastructure on OpenBSD. That led me into the OpenBSD project, first through the ports system and later through kernel development. From 2006–2011, I contributed more than 800 kernel-level C commits across the audio and USB subsystems, working on device drivers, suspend/resume, device lifecycle and concurrency problems, and audio infrastructure.

After a long career as a self-employed artist and business owner, I've returned my professional focus to software engineering. My current projects combine that earlier Unix and systems experience with modern application development.

## Current Work

### [OpenBSD Device Support Database](https://github.com/jakemsr/obsd-device-support)

A searchable database of hardware supported by OpenBSD. The project extracts hardware identifiers from OpenBSD driver source code and combines them with additional device information to make hardware support easier to find using real-world product names.

I'm building the full system: data extraction and normalization, PostgreSQL data modeling, APIs, authentication, user-submitted device reports, source provenance, and review and verification workflows.

**TypeScript · Next.js · PostgreSQL · Prisma · Better Auth**

[Live site](https://obsd-device-support.vercel.app/)

### [hwinspect](https://github.com/jakemsr/hwinspect)

A C++20 utility for examining hardware on an OpenBSD system and querying the Device Support Database for information about detected devices.

It combines OpenBSD system interfaces with command-output parsing, HTTP requests, JSON processing, concurrent database lookups, and structured error handling.

**C++20 · OpenBSD · libcurl · JSON**


