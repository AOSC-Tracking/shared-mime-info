
if build_machine.system() != 'windows'
    install_man('update-mime-database.1')
endif

freedesktop_org_xml = custom_target(
    input: 'freedesktop.org.xml.in',
    output: 'freedesktop.org.xml',
    command: [
      'msgfmt', '--xml', '-d', meson.project_source_root() / 'po',
      '--template', '@INPUT@',
      '--preserve-tags',
      '-o', '@OUTPUT@',
    ],
    env: {
      'GETTEXTDATADIRS': meson.project_source_root() / 'data',
    },
    install: true,
    install_dir: get_option('datadir') / 'mime' / 'packages',
)

install_data(
  [ 'its/shared-mime-info.loc', 'its/shared-mime-info.its', ],
  install_dir : get_option('datadir') / 'gettext/its'
)

if get_option('build-spec')
    custom_target('shared-mime-info-spec-html',
        input : 'shared-mime-info-spec.xml',
        output: 'shared-mime-info-spec-html',
        command: [
            xmlto,
            '-o', '@OUTPUT@',
            'html-nochunks',
            '@INPUT@',
        ],
        build_by_default: true,
)
endif
