# This module is included by the Bok root build.
set(sources
    interpret_boolean/export.cpp
    interpret_boolean/import_default.cpp
)
add_library(bok_interpret_boolean STATIC ${sources})
target_include_directories(bok_interpret_boolean PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_interpret_boolean PUBLIC bok_boolean bok_parse_expression bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/export_expr.cpp
        tests/expression.cpp
        tests/import_expr.cpp
        tests/test_composition.cpp
        tests/test_expression.cpp
    )
    if(test_sources)
        add_executable(bok_interpret_boolean_test ${test_sources})
        target_include_directories(bok_interpret_boolean_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_interpret_boolean_test PRIVATE bok_interpret_boolean bok_boolean bok_parse_expression bok_parse bok_common GTest::gtest_main)
        add_test(NAME interpret_boolean COMMAND bok_interpret_boolean_test)
    endif()
endif()
