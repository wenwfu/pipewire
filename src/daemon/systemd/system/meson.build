systemd = dependency('systemd', required : get_option('systemd-system-service'))
if not systemd.found()
  subdir_done()
endif

systemd_system_services_dir = systemd.get_variable('systemdsystemunitdir', pkgconfig_define : [ 'rootprefix', prefix])
if get_option('systemd-system-unit-dir') != ''
  systemd_system_services_dir = get_option('systemd-system-unit-dir')
endif

install_data(sources : ['pipewire.socket', 'pipewire-manager.socket', 'pipewire-pulse.socket' ],
             install_dir : systemd_system_services_dir)

systemd_config = configuration_data()
systemd_config.set('PW_BINARY', pipewire_bindir / 'pipewire')
systemd_config.set('PW_PULSE_BINARY', pipewire_bindir / 'pipewire-pulse')

# With device activation, systemd's controlC* udev rule starts the service
# through sound.target instead of default.target.
if get_option('systemd-system-device-activation')
  systemd_config.set('PW_SYSTEM_WANTED_BY', 'sound.target')
else
  systemd_config.set('PW_SYSTEM_WANTED_BY', 'default.target')
endif

configure_file(input : 'pipewire.service.in',
               output : 'pipewire.service',
               configuration : systemd_config,
               install_dir : systemd_system_services_dir)

configure_file(input : 'pipewire-pulse.service.in',
               output : 'pipewire-pulse.service',
               configuration : systemd_config,
               install_dir : systemd_system_services_dir)

if get_option('systemd-system-device-activation')
  foreach unit : ['pipewire.service', 'pipewire.socket', 'pipewire-manager.socket']
    install_data(sources : unit + '-device-activation.conf',
                 rename : 'device-activation.conf',
                 install_dir : systemd_system_services_dir / unit + '.d')
  endforeach
endif
