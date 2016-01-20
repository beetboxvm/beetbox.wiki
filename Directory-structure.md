Proposed directory structure

Host machine:
```
/.
  .beetbox.yml
  Vagrantfile
  web/
    index.php
```

Inside VM:
```
/beetbox/
  ...
  ansible/
  ...
/www/
  app
    web/
      index.php
  .beetbox.yml
  Vagrantfile
```