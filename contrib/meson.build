# SPDX-FileCopyrightText: 2025 Rahul Sandhu <nvraxn@gmail.com>
# SPDX-License-Identifier: MIT

contrib_units = []

if kanshi.enabled()
  contrib_units += 'kanshi.service'
endif

if swayidle.enabled()
  contrib_units += 'swayidle.service'
endif

install_data(
  contrib_units,
  install_dir: systemduserunitdir,
)
