# SPDX-FileCopyrightText: 2025 Rahul Sandhu <nvraxn@gmail.com>
# SPDX-License-Identifier: MIT

project(
  'sway-systemd-integration',
  license: 'MIT',
  license_files: 'COPYING',
  meson_version: '>= 1.1.0',  # for feature.enable_auto_if()
  version: '0.1.0',
)

# TODO: Add minimum version for logind's LockedHint property
systemd_dep = dependency(
  'systemd',
  required: true,
)

systemduserunitdir = get_option('systemduserunitdir')
if systemduserunitdir == ''
  systemduserunitdir = systemd_dep.get_variable(
    pkgconfig: 'systemduserunitdir',
    pkgconfig_define: ['prefix', get_option('prefix')],
  )
endif

kanshi = get_option('kanshi')
kanshi_bin = find_program(
  'kanshi',
  required: false,
)
kanshi = kanshi.enable_auto_if(kanshi_bin.found())

swayidle = get_option('swayidle')
swayidle_bin = find_program(
  'swayidle',
  required: false,
)
swayidle = swayidle.enable_auto_if(swayidle_bin.found())

subdir('units')
subdir('contrib')
