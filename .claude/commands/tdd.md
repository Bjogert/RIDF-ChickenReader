# Test-Driven Development Command

**Usage**: `/tdd <feature-description>`

**Description**: Implement new features using test-driven development approach for embedded systems.

## Process
1. **Write failing test first** - Create test in `test/` directory
2. **Run test to confirm failure** - Use `pio test` to verify test fails
3. **Write minimal code** - Implement just enough to make test pass
4. **Run test to confirm pass** - Verify the test now passes
5. **Refactor if needed** - Clean up code while keeping tests green
6. **Integrate with hardware** - Test with actual ESP32 and RFID reader
7. **Update documentation** - Add to README if it's a user-facing feature

## Example
```
/tdd rfid-tag-validation
```

This would:
1. Create `test/test_rfid_validation.cpp` with failing tests
2. Run `pio test` to confirm red state
3. Implement `validateRFIDTag()` function in appropriate file
4. Run tests until green
5. Refactor for clean code
6. Test on real hardware with known RFID tags
7. Update documentation with new validation rules

## Embedded Testing Considerations
- **Hardware simulation** - Mock RFID reader responses for unit tests
- **Integration testing** - Test with real ESP32 when possible
- **Serial output verification** - Capture and validate debug output
- **MQTT message testing** - Verify correct message publishing
- **Memory constraints** - Ensure tests don't exceed ESP32 limits
- **Cross-environment testing** - Test nestA/nestB/nestC variants

## Test Structure Example
```cpp
#include <unity.h>
#include "main.h"

void test_rfid_tag_validation_valid_tag() {
    // Arrange
    String validTag = "2003E98C8";
    
    // Act
    bool result = validateRFIDTag(validTag);
    
    // Assert
    TEST_ASSERT_TRUE(result);
}

void test_rfid_tag_validation_invalid_tag() {
    // Arrange
    String invalidTag = "INVALID";
    
    // Act
    bool result = validateRFIDTag(invalidTag);
    
    // Assert
    TEST_ASSERT_FALSE(result);
}

void setup() {
    UNITY_BEGIN();
    RUN_TEST(test_rfid_tag_validation_valid_tag);
    RUN_TEST(test_rfid_tag_validation_invalid_tag);
    UNITY_END();
}
```

## Notes
- PlatformIO uses Unity test framework for C++
- Tests run on native platform, not ESP32 (unless specified)
- Use `pio test -e native` for fast unit tests
- Use `pio test -e wemos_d1_mini32` for on-device testing
- Mock external dependencies (WiFi, MQTT) for reliable unit tests
