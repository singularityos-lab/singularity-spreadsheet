project('singularity-spreadsheet', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-spreadsheet"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)
  add_project_arguments('-w', language: 'c')

  cc       = meson.get_compiler('c')
  gee_dep  = dependency('gee-0.8')
  gio_dep  = dependency('gio-2.0')
  xml_dep  = dependency('libxml-2.0')
  zlib_dep = dependency('zlib')
  math_dep = cc.find_library('m')
  json_dep = dependency('json-glib-1.0')
  soup_dep = dependency('libsoup-3.0')
  sqlite_dep = dependency('sqlite3')

  engine = files(
    'legacy/src/engine/value.vala',
    'legacy/src/engine/address.vala',
    'legacy/src/engine/formula.vala',
    'legacy/src/engine/workbook.vala',
    'legacy/src/engine/chart_model.vala',
    'legacy/src/engine/chart_resolve.vala',
    'legacy/src/engine/chart_lookup.vala',
    'legacy/src/engine/diagrams.vala',
    'legacy/src/engine/functions_image.vala',
    'legacy/src/engine/lambda.vala',
    'legacy/src/engine/tables.vala',
    'legacy/src/engine/comments.vala',
    'legacy/src/engine/revisions.vala',
    'legacy/src/engine/workbook_compare.vala',
    'legacy/src/engine/live_sheet.vala',
    'legacy/src/engine/calc_graph.vala',
    'legacy/src/engine/numformat.vala',
    'legacy/src/engine/evaluator.vala',
    'legacy/src/engine/functions.vala',
    'legacy/src/engine/functions_text.vala',
    'legacy/src/engine/functions_stats.vala',
    'legacy/src/engine/functions_lookup.vala',
    'legacy/src/engine/functions_date.vala',
    'legacy/src/engine/functions_eng.vala',
    'legacy/src/engine/functions_db.vala',
    'legacy/src/engine/functions_fin.vala',
    'legacy/src/engine/functions_math.vala',
    'legacy/src/engine/functions_web.vala',
    'legacy/src/engine/functions_dist.vala',
    'legacy/src/engine/functions_text2.vala',
    'legacy/src/engine/functions_array.vala',
    'legacy/src/engine/datamodel.vala',
    'legacy/src/engine/functions_matrix.vala',
    'legacy/src/engine/functions_lambda.vala',
    'legacy/src/engine/document.vala',
    'legacy/src/engine/layout.vala',
    'legacy/src/engine/protection.vala',
    'legacy/src/engine/validation.vala',
    'legacy/src/engine/outline.vala',
    'legacy/src/engine/cell_styles.vala',
    'legacy/src/engine/flashfill.vala',
    'legacy/src/engine/edit_tools.vala',
    'legacy/src/engine/sortfilter.vala',
    'legacy/src/engine/pivot.vala',
    'legacy/src/engine/whatif.vala',
    'legacy/src/engine/solver.vala',
    'legacy/src/engine/query.vala',
    'legacy/src/engine/analysis.vala',
    'legacy/src/engine/datatypes.vala',
    'legacy/src/engine/linked_types.vala',
    'legacy/src/engine/pagesetup.vala',
    'legacy/src/engine/audit.vala',
    'legacy/src/engine/script.vala',
    'legacy/src/engine/script_store.vala',
    'legacy/src/engine/script_recorder.vala',
    'legacy/src/engine/script_lib.vala',
    'legacy/src/engine/script_runner.vala',
  )

  io = files(
    'legacy/src/io/zip.vala',
    'legacy/src/io/xlsx.vala',
    'legacy/src/io/xlsx_writer.vala',
    'legacy/src/io/xlsx_tables.vala',
    'legacy/src/io/cond_xml.vala',
    'legacy/src/io/html.vala',
    'legacy/src/io/xlsx_parts.vala',
    'legacy/src/io/xlsx_extras.vala',
    'legacy/src/io/xlsx_drawing.vala',
    'legacy/src/io/csv.vala',
    'legacy/src/io/ods.vala',
    'legacy/src/io/ods_format.vala',
    'legacy/src/io/ods_extras.vala',
    'legacy/src/io/xls.vala',
    'legacy/src/io/xls_functions.vala',
    'legacy/src/io/xlsb.vala',
    'legacy/src/io/xls_writer.vala',
    'legacy/src/io/xlsb_writer.vala',
    'legacy/src/io/ods_drawing.vala',
    'legacy/src/io/edit_io.vala',
    'legacy/src/io/print_io.vala',
    'legacy/src/io/vba.vala',
    'legacy/src/io/cfb_writer.vala',
    'legacy/src/io/edit_ods.vala',
    'legacy/src/io/aes.vala',
    'legacy/src/io/office_crypto.vala',
    'legacy/src/io/analysis_io.vala',
    'legacy/src/io/pivot_xlsx.vala',
    'legacy/src/io/comments_io.vala',
    'legacy/src/io/revisions_io.vala',
  )

  gtk_dep = dependency('sit-1')
  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  engine_lib = static_library('spreadsheet-engine',
    engine + io,
    dependencies: [gee_dep, gio_dep, xml_dep, zlib_dep, math_dep, json_dep, soup_dep, sqlite_dep, gtk_dep, libsingularity_dep, dependency('pangocairo')],
    vala_args: ['--pkg', 'zlib'],
    c_args: ['-DSS_SYSCONFDIR="' + (get_option('prefix') / get_option('sysconfdir')) + '"'],
    pic: true,
  )

  engine_dep = declare_dependency(
    link_with: engine_lib,
    dependencies: [gee_dep, gio_dep, xml_dep, zlib_dep, math_dep, json_dep, soup_dep, sqlite_dep, gtk_dep, libsingularity_dep, dependency('pangocairo')],
  )

  io_test = executable('spreadsheet-io-test',
    files('legacy/tests/io_test.vala'),
    dependencies: [engine_dep],
    vala_args: ['--pkg', 'zlib'],
  )
  test('io', io_test)

  gnome = import('gnome')
  resources = gnome.compile_resources(
    'singularity-spreadsheet-resources',
    'resources/dev.sinty.spreadsheet.gresource.xml',
    source_dir: meson.current_source_dir() / 'data' / 'icons',
  )

  ui = files(
    'legacy/src/ui/chart.vala',
    'legacy/src/ui/chart_dialog.vala',
    'legacy/src/ui/objects_ui.vala',
    'legacy/src/ui/grid.vala',
    'legacy/src/ui/popovers.vala',
    'legacy/src/ui/dialogs.vala',
    'legacy/src/ui/links.vala',
    'legacy/src/ui/print.vala',
    'legacy/src/ui/print_setup.vala',
    'legacy/src/ui/audit.vala',
    'legacy/src/ui/script_editor.vala',
    'legacy/src/ui/window.vala',
    'legacy/src/ui/template_gallery.vala',
    'legacy/src/ui/table_ui.vala',
    'legacy/src/ui/proofing.vala',
    'legacy/src/ui/versions.vala',
    'legacy/src/ui/cond_icons.vala',
    'legacy/src/ui/cond_rules.vala',
    'legacy/src/ui/templates_more.vala',
    'legacy/src/ui/app.vala',
    'legacy/src/ui/chart_link.vala',
    'legacy/src/ui/cloud_actions.vala',
    'legacy/src/ui/comments_ui.vala',
    'legacy/src/ui/review_ui.vala',
    'legacy/src/ui/live_ui.vala',
    'legacy/src/ui/collab_bus.vala',
    'legacy/src/ui/outline_gutter.vala',
    'legacy/src/ui/edit_overlay.vala',
    'legacy/src/ui/edit_dialogs.vala',
    'legacy/src/ui/edit_actions.vala',
    'legacy/src/ui/filter_ui.vala',
    'legacy/src/ui/analysis_form.vala',
    'legacy/src/ui/analysis_ui.vala',
    'legacy/src/ui/datamodel_ui.vala',
    'legacy/src/ui/pivot_panel.vala',
    'legacy/src/ui/agent_intents.vala',
    'legacy/src/ui/query_editor.vala',
    'legacy/src/ui/ribbon.vala',
  )

  executable('singularity-spreadsheet',
    ui + [resources],
    dependencies: [engine_dep, gtk_dep, libsingularity_dep, dependency('pangocairo')],
    vala_args: ['--pkg', 'zlib'],
    install: true
  )

  shared_module('singularity-spreadsheet-widget',
    files('legacy/widget/pinned_cell_widget.vala'),
    dependencies: [engine_dep, gtk_dep, dependency('gio-unix-2.0'), libsingularity_dep],
    vala_args: ['--pkg', 'zlib'],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )

  foreach t : ['engine', 'doc', 'calc', 'functions_a', 'functions_b', 'analysis', 'linked', 'fidelity', 'audit', 'edit', 'charts', 'comments', 'review', 'live', 'vba']
    exe = executable('spreadsheet-' + t.replace('_', '-') + '-test',
      files('legacy/tests/' + t + '_test.vala'),
      dependencies: [engine_dep],
      vala_args: ['--pkg', 'zlib'],
    )
    test(t == 'doc' ? 'document' : t, exe, timeout: 300)
  endforeach
else
  foundation_widget = get_option('foundation_widget')
  if foundation_binary == '' or foundation_widget == ''
    foundationc = find_program('foundationc')
  endif

  if foundation_binary == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-spreadsheet', check: true)
    custom_target('singularity-spreadsheet',
      output: 'singularity-spreadsheet',
      command: [foundationc, 'build', meson.current_source_dir() / 'singularity-spreadsheet',
                '--backend', 'llvm', '-o', '@OUTPUT@'],
      build_always_stale: true,
      build_by_default: true,
      install: true,
      install_dir: get_option('bindir')
    )
  else
    install_data(foundation_binary,
      rename: 'singularity-spreadsheet',
      install_mode: 'rwxr-xr-x',
      install_dir: get_option('bindir')
    )
  endif

  widget_dir = get_option('libdir') / 'singularity' / 'widgets'
  if foundation_widget == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
    widget_bundle = custom_target('widget-bundle',
      output: 'widget-bundle',
      command: [foundationc, 'build-library', meson.current_source_dir() / 'widget',
                '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
      build_always_stale: true
    )
    custom_target('widget-module',
      input: widget_bundle,
      output: 'libsingularity-spreadsheet-widget.so',
      command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_spreadsheet_widget.so', '@OUTPUT@'],
      build_by_default: true,
      install: true,
      install_dir: widget_dir
    )
  else
    install_data(foundation_widget,
      rename: 'libsingularity-spreadsheet-widget.so',
      install_mode: 'rwxr-xr-x',
      install_dir: widget_dir
    )
  endif

  install_subdir('data/icons/symbolic',
    install_dir: get_option('datadir') / 'singularity-spreadsheet' / 'icons' / 'hicolor' / 'scalable' / 'actions',
    strip_directory: true
  )
endif

install_data('widget/dev.sinty.spreadsheet.pinned-cell.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_data('data/dev.sinty.spreadsheet.open.ini',
  install_dir: get_option('datadir') / 'singularity' / 'files-actions'
)

install_data('data/dev.sinty.spreadsheet.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.spreadsheet.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/capabilities/dev.sinty.Collab.Sheet1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities')
install_data('data/capabilities/dev.sinty.Spreadsheet1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities'
)

install_data('data/dev.sinty.spreadsheet.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/icons/dev.sinty.spreadsheet.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.spreadsheet.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
      'data/icons/iride/layers/014.svg',
      'data/icons/iride/layers/015.svg',
      'data/icons/iride/layers/016.svg',
      'data/icons/iride/layers/017.svg',
      'data/icons/iride/layers/018.svg',
      'data/icons/iride/layers/019.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_data('data/data-types.conf',
  install_dir: get_option('sysconfdir') / 'singularity' / 'spreadsheet'
)

spreadsheet_service_conf = configuration_data()
spreadsheet_service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.spreadsheet.service.in',
  output: 'dev.sinty.spreadsheet.service',
  configuration: spreadsheet_service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
