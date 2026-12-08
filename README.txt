
The mysql_ansible_role.

= Test =

  cd $ansible_root/roles/mysql ;
  molecule destroy  -s restore_db_docker
  molecule create   -s restore_db_docker
  molecule converge -s restore_db_docker
  molecule test     -s restore_db_docker



