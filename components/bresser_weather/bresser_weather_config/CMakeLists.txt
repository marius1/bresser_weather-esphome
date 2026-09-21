# A source-free helper component; the receiver library remains an upstream
# dependency registered with cg.add_library(). Do not require it here: ESPHome's
# converted libraries already require the project's managed components.
idf_component_register()

# ESP-IDF also evaluates this file in script mode to discover dependencies.
if(CMAKE_SCRIPT_MODE_FILE)
    return()
endif()

# Deferred calls run in the top-level directory's scope, not this directory's.
get_filename_component(custom_config
    "${CMAKE_CURRENT_LIST_DIR}/../WeatherSensorCfg.h" ABSOLUTE)
set_property(GLOBAL PROPERTY BRESSER_WEATHER_CUSTOM_CONFIG "${custom_config}")

function(bresser_weather_apply_receiver_config)
    get_property(custom_config GLOBAL PROPERTY BRESSER_WEATHER_CUSTOM_CONFIG)
    idf_component_get_property(receiver_target
        BresserWeatherSensorReceiver COMPONENT_LIB)
    idf_component_get_property(receiver_dir
        BresserWeatherSensorReceiver COMPONENT_DIR)

    if(NOT TARGET "${receiver_target}")
        message(FATAL_ERROR "BresserWeatherSensorReceiver target was not created")
    endif()

    # cg.add_library() downloads RadioLib but does not translate the receiver's
    # library.properties dependency into a CMake requirement. Link its target
    # here to propagate include paths and the link dependency. This must be
    # PUBLIC because WeatherSensor.h itself includes RadioLib.h.
    idf_component_get_property(radiolib_target RadioLib COMPONENT_LIB)
    if(NOT TARGET "${radiolib_target}")
        message(FATAL_ERROR "RadioLib target was not created")
    endif()
    target_link_libraries("${receiver_target}" PUBLIC "${radiolib_target}")
    message(STATUS "Bresser receiver dependency: RadioLib")

    # This override depends on both headers sharing the same include guard.
    # Fail explicitly after an incompatible library upgrade rather than silently
    # compiling the receiver with its original board/pin configuration.
    foreach(config_header IN ITEMS
        "${custom_config}" "${receiver_dir}/src/WeatherSensorCfg.h")
        if(NOT EXISTS "${config_header}")
            message(FATAL_ERROR "Bresser configuration header not found: ${config_header}")
        endif()
        file(READ "${config_header}" config_contents)
        if(NOT config_contents MATCHES "#[ \t]*define[ \t]+WEATHER_SENSOR_CFG_H([ \t\r\n]|$)")
            message(FATAL_ERROR
                "Bresser configuration override requires the WEATHER_SENSOR_CFG_H include guard: ${config_header}")
        endif()
    endforeach()

    # PRIVATE keeps the option off dependent components; the language condition
    # keeps Arduino.h out of C/assembly sources. SHELL preserves the argument pair
    # during CMake option de-duplication, including paths containing spaces.
    target_compile_options("${receiver_target}" PRIVATE
        "$<$<COMPILE_LANGUAGE:CXX>:SHELL:-include \"${custom_config}\">"
    )
    message(STATUS "Bresser receiver configuration override: ${custom_config}")
endfunction()

# Wait until all IDF components have created their targets. This also avoids
# depending on ESP-IDF's component traversal order.
cmake_language(DEFER DIRECTORY "${CMAKE_SOURCE_DIR}"
    CALL bresser_weather_apply_receiver_config)
