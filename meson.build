project ('grf', 'c',
  version         : '0.1.31',
  default_options : ['warning_level=3', 'c_std=c17']
)

compiler = meson.get_compiler ('c')
config_h = configuration_data ()

config_h.set ('HAS_UNISTD_H',   compiler.has_header ('unistd.h'))
config_h.set ('HAS_LIBGEN_H',   compiler.has_header ('libgen.h'))
config_h.set ('HAS_SYS_TIME_H', compiler.has_header ('sys/time.h'))

zlib_dep = dependency ('zlib')

grf_inc = include_directories ('includes')

configure_file (output: 'config.h', configuration: config_h)

subdir ('src')
