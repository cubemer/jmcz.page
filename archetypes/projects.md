---
title: "{{ replace .Name "-" " " | lower }}"
date: {{ .Date }}
description: ""      # one line, shows in lists
status: ""           # live / building / shelved
live: ""             # live link, only once you've checked it loads
repo: ""
stack: []
weight: 0            # lower = higher on the list
draft: true          # flip to false to publish
---
