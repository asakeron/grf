project ('grf', 'c',
  version         : '0.1.31',
  default_options : ['warning_level=everything', 'c_std=c99'],
)

zlib_dep = dependency ('zlib')

if 'windows' == target_machine.system ()
  add_project_arguments ('-D__WIN32', language : 'c')
endif

if get_option ('debug')
  add_project_arguments ('-D__DEBUG', language : 'c')
endif

grf_inc = include_directories ('includes')
grf_src = ['src/zlib.c', 'src/euc_kr.c', 'src/hash_tables.c',
           'src/grf.c', 'src/main.c']
grf_lib = library ('grf', grf_src,
  dependencies        : zlib_dep,
  include_directories : grf_inc
)
grf_dep = declare_dependency (
  include_directories : grf_inc, 
  dependencies        : zlib_dep,
  link_with           : grf_lib
)

grf_test = executable ('grf_test', ['src/test.c'], dependencies: grf_dep)

subdir ('examples')
