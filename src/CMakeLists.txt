add_library(
  coredumper
  STATIC
  coredumper.c
  thread_lister.c
  elfcore.cc
  linuxthreads.cc
  )

target_include_directories(
  coredumper PUBLIC
  $<BUILD_INTERFACE:${COREDUMPER_SRC_DIR}/include/>
  $<INSTALL_INTERFACE:include>
  )
set_target_properties(
  coredumper PROPERTIES PUBLIC_HEADER
  "../include/coredumper/coredumper.h"
  )

target_compile_options(
  coredumper PRIVATE
  $<$<COMPILE_LANG_AND_ID:CXX,Clang,AppleClang>:-Wdeprecated-volatile>
  $<$<COMPILE_LANG_AND_ID:CXX,GNU>:-Wvolatile>
)

target_link_libraries(coredumper ${CMAKE_THREAD_LIBS_INIT})

export(TARGETS coredumper FILE "coredumper.cmake")
install(
  TARGETS coredumper
  EXPORT coredumper
  ARCHIVE DESTINATION lib
  PUBLIC_HEADER DESTINATION include/coredumper
  LIBRARY DESTINATION lib)
install(EXPORT coredumper DESTINATION cmake)
