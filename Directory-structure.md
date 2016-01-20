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