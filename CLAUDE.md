# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a simple Java playground project configured for IntelliJ IDEA with JDK 17. The project uses IntelliJ's native build system (no Maven or Gradle).

## Build and Run Commands

### Compile
```bash
javac -d out/production/claude-java-playground src/main/java/Main.java
```

### Run
```bash
java -cp out/production/claude-java-playground Main
```

### Compile and Run (one-liner)
```bash
javac -d out/production/claude-java-playground src/main/java/Main.java && java -cp out/production/claude-java-playground Main
```

## Project Structure

- `src/main/java/` - Source files (standard Java structure)
- `out/production/claude-java-playground/` - Compiled class files
- `.idea/` - IntelliJ IDEA project configuration

## Configuration

- **JDK Version**: 17
- **Language Level**: JDK 17
- **Build System**: IntelliJ IDEA native (no build tool)
- **Output Directory**: `out/`
