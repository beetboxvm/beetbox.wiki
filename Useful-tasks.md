Install [DCR](https://github.com/alexdesignworks/dcr)

File `.beetbox/tasks/post/dcr.yml`

```
---
- name: Install DCR and dependencies.
  composer:
    command: require
    arguments: alexdesignworks/dcr
    working_dir: "{{ beet_base }}"
  become: no

- name: Install DCR for current project.
  command: vendor/bin/dcr install
  args:
    chdir: "{{ beet_base }}"
  become: no

```