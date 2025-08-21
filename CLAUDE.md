# 🐔 RIDF Chicken Reader - Claude AI Instructions

## Project Overview
This is a **PlatformIO-based ESP32 project** that monitors chickens using RFID technology. The system tracks individual chickens entering/exiting nesting boxes and publishes data to Home Assistant via MQTT.

### Technology Stack
- **Platform**: ESP32 (Wemos D1 Mini32)
- **Framework**: Arduino
- **Build Tool**: PlatformIO
- **Languages**: C++ (Arduino-style)
- **Communication**: WiFi + MQTT
- **Hardware**: EL125 125KHz RFID Reader

### Key Libraries
- `ArduinoJson` - JSON handling for MQTT messages
- `ESPAsyncWebServer` - Web server functionality  
- `PubSubClient` - MQTT client communication

## Coding Standards & Style

### C++ Style Guidelines
- **Naming**: Use camelCase for variables/functions, PascalCase for classes
- **Constants**: Use UPPER_CASE for #define constants
- **Indentation**: 2 spaces (Arduino IDE standard)
- **Braces**: K&R style (opening brace on same line)
- **Comments**: Use `//` for single line, `/* */` for blocks

### Code Organization
- **Main logic**: `src/main.cpp`
- **Configuration**: `platformio.ini` 
- **Secrets**: `include/secrets.h` (NEVER read this file - it contains WiFi/MQTT credentials)
- **Libraries**: `lib/` directory for custom libraries
- **Tests**: `test/` directory

### MQTT Topic Structure
Topics follow pattern: `chickens/nest{TAG}/{topic}` where TAG = A/B/C
- `status` - Current nest state (JSON)
- `occupant` - Current chicken name(s)
- `duration` - Visit duration when chicken leaves
- `visits` - Visit analytics data
- `system/status` - Device heartbeat

## Development Workflow

### Git Policy
- **Always use feature branches** - Never commit directly to main
- **Conventional commits** - Use format: `type(scope): description`
  - `feat:` - New features
  - `fix:` - Bug fixes  
  - `docs:` - Documentation changes
  - `refactor:` - Code refactoring
  - `test:` - Adding/updating tests
  - `chore:` - Build process, dependencies

### Testing Policy
- **Hardware testing required** - This is embedded code that controls real hardware
- **Serial monitor testing** - Always verify output via PlatformIO serial monitor
- **MQTT testing** - Verify messages publish correctly to broker
- **Multi-environment testing** - Test nestA, nestB, nestC configurations

### Build Commands (PowerShell)
```powershell
# Build for specific nest
pio run -e nestA
pio run -e nestB  
pio run -e nestC

# Upload to device (ask before doing this!)
pio run -e nestA -t upload

# Monitor serial output
pio device monitor
```

## Security Guidelines

### Strictly Forbidden
- **NEVER read or modify `include/secrets.h`** - Contains WiFi/MQTT credentials
- **NEVER commit credentials** - secrets.h is gitignored for a reason
- **NEVER use destructive commands** without explicit approval
- **NEVER push directly to main branch**

### Safe Operations
- Reading source code in `src/`, `lib/`, `test/`
- Reading documentation files
- Building/compiling code (without upload)
- Running tests and checks
- Git status/log/diff operations

## Project Context & Goals

### Current State
- **14 chickens** with unique RFID tags in database
- **Multi-nest support** - 3 nest configurations (A/B/C)
- **Home Assistant integration** - Real-time monitoring dashboard
- **Production deployed** - Live chicken monitoring system

### Common Tasks
1. **Adding new chickens** - Update chickenDatabase[] array with new RFID tags
2. **MQTT debugging** - Analyze message publishing and topic structure
3. **Hardware troubleshooting** - Serial monitor analysis for RFID detection issues
4. **Performance optimization** - Improve detection accuracy and reduce false positives

### Architecture Notes
- **Dual power configuration** - VIN + 3.3V required for RFID reader stability
- **Reset-based detection** - Uses GPIO18 to reset reader for presence checking
- **Anti-spam logic** - Only publishes on actual state changes
- **Session management** - Tracks visit duration and chicken changes within sessions

## Development Tips

### When Working on This Project
1. **Check serial monitor output** - Most debugging info appears there
2. **Understand the MQTT topics** - Each nest has its own namespace
3. **Test with multiple environments** - nestA/nestB/nestC have different build flags
4. **Consider hardware constraints** - ESP32 memory and processing limitations
5. **Verify RFID tag format** - Tags are 8-character hex strings

### Common Issues
- **RFID detection failures** - Usually hardware wiring or power issues
- **MQTT connection drops** - Network stability or broker configuration
- **False positive detections** - Timing logic in presence detection code
- **Memory issues** - Large JSON objects or string concatenation

### Useful PlatformIO Commands
```bash
pio check          # Static analysis
pio test           # Run unit tests  
pio device list    # Show connected devices
pio lib search     # Search for libraries
```

## AI Assistant Guidelines

### When Helping with This Project
- **Ask before modifying core logic** - Chicken detection code is critical
- **Explain hardware implications** - Changes can affect real chicken monitoring
- **Consider all nest variants** - Changes should work for nestA/nestB/nestC
- **Test thoroughly** - This isn't just code, it's monitoring live animals
- **Document changes clearly** - Other developers need to understand modifications

### Best Practices for Assistance
- Read existing code thoroughly before suggesting changes
- Understand the MQTT message flow and Home Assistant integration
- Consider power consumption and ESP32 limitations
- Respect the security model - never access secrets or credentials
- Use feature branches and proper commit messages
- Test with realistic scenarios and edge cases

---

**Remember**: This system monitors real chickens! 🐔 Any changes affect actual livestock monitoring, so always consider the real-world implications of code modifications.
