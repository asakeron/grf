grf_src = ['zlib.c', 'euc_kr.c', 'grf.c', 'hash_tables.c']

grf_lib = static_library (
  'grf', grf_src,
  include_directories : grf_inc,
  dependencies        : [zlib_dep]
)

grf_dep = declare_dependency (
  link_with           : [grf_lib],
  include_directories : grf_inc
)

executable ('grf-extract', ['grf_extract.c'], dependencies: [grf_dep])
executable ('grf-test', ['test.c'], dependencies: [grf_dep])
