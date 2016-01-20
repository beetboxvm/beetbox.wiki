Proposed directory structure

Host machine:
```
/.
  .beetbox.yml
  Vagrantfile
  web/
    index.php
  .beetbox/
    ansible/
```

Inside VM:
```
/www/
  app        <-- maps to root dir on host machine
    web/
      index.php
  .beetbox.yml
  Vagrantfile
/beetbox/    <-- maps to .beetbox on host machine
  ...
  ansible/
  ...
```