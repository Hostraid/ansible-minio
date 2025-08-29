
# MinIO
==========

### Установка/настройка MinIO и нужных для работы компонентов

Роль берет список хостов из группы указанной переменной **[minio_cluster_group]**.

По умолчанию это группа [minio_cluster]

```
minio_cluster_group                      : minio_cluster
```

Пример заполнения группы [minio_cluster]. Переменная ansible_host (имя или ip адрес хоста) должна быть указанна, для корректного составления списка эндпоинтов в шаблонах.

```
[minio_cluster]
deb-extra1 ansible_host=10.1.0.21
deb-extra2 ansible_host=10.1.0.22
deb-extra3 ansible_host=10.1.0.23
deb-extra4 ansible_host=10.1.0.24
```
При использовании TLS необходимо укзать FQDN

```
[minio_cluster]
deb-extra1 ansible_host=deb-extra1.cbr.akelon.com
deb-extra2 ansible_host=deb-extra2.cbr.akelon.com
deb-extra3 ansible_host=deb-extra3.cbr.akelon.com
deb-extra4 ansible_host=deb-extra4.cbr.akelon.com
```


**Важные переменные определяющие работу роли**

- ** Нужно ли удаление сервера и клиента  перед установкой** (если требуется):  
  
  ```yaml
  minio_remove_server: true
  minio_remove_client: true
```
- **Нужно ли удаление данных с дисков презентованных minio перед установкой**:  

 ```yaml
  minio_remove_datastore: fasle
   ```

- **Установка сервера и клиента. Установка клиента - опциональна**:  
  ```yaml
  minio_install_server: true
  minio_install_client: true
```

* **Режим работы MinIO**:

  * Кластерный:
  
```yaml
  *minio_server_cluster_mode: true
```  
  * Одиночная нода: 
```yaml
  minio_server_cluster_mode: false
```

  > Если в группе [minio_cluster] несколько хостов и переменная `minio_server_cluster_mode=false` — все они будут развернуты в **single-node** режиме.

* **Каталоги (диски), предоставленные для MinIO**:
В зависимости от значаения переменной minio_server_cluster_mode они будут по разному записываться в конфиг
Имена дисков в примере совпадают с именами дисков по проекту

  ```yaml
  minio_server_make_datadirs: true
  minio_server_datadirs:
    - /mnt/disk1/minio
    - /mnt/disk2/minio
    - /mnt/disk3/minio
    - /mnt/disk4/minio
  ```

  > Если эндпоинтв заданы в перемнной `minio_server_cluster_nodes` в формате `http://node1.example.com/mnt/disk1`, то применятся именно они, имеют **наивысший приоритет**.

* **Скачивание бинарных файлов**:
  Можно указать собственный артефактори, если не задать эти переменные то будет использовать дефолтные ссылки на официальные зеркала минио:

  ```yaml
  _minio_server_download_url: "https://.../minio.RELEASE.2025-04-22T22-12-26Z"
  _minio_client_download_url: "https://.../mc.RELEASE.2025-04-16T18-13-26Z"
  ```

* **Проверка контрольных сумм**:

```yaml
  minio\_verify\_checksum: false
```

  > При работе с Artifactory следует указывать **`false`**.

* **Учетные данные для Artifactory (vault)**:

  ```yaml
  jf_username: some_name
  jf_password: some_password
  ```

* **Учетные данные MinIO (vault)**:

  ```yaml
  minio_root_user: "minioadmin"
  minio_root_password: "supersecret"
  ```

* **Путь к логам и длительность хранения логов**:

  ```yaml
  minio_log_dir: /var/log/minio
  minio_logrotate_rotate: 30
  ```
* **Сетевые настройки**:

какие адреса слушает minio - в двнном примере все

```yaml
minio_server_addr                       : "0.0.0.0"
```

порты используемые minio

```yaml
minio_server_port                       : "9091"
minio_console_port                      : "9092"
```
 


* **Метрики Prometheus**:
```
  minio_prometheus_auth_type_public: true*
```
  > При таком значении переменной метрики доступны без аутентификации по адресу:
  > `http://<host>:<minio_server_port>/minio/v2/metrics/`

* ** Отключение TLS**:
```yaml
  minio_enable_tls: false
```

* **Регион (совместимость с S3 клиентами)**:

```yaml  
  minio\_site\_region: "eu-west-1"
```

* **Пользователи (по умолчанию пусто)**:

  ```yaml
  minio_users: []
  ```

* **Бакеты (пример)**:

  ```yaml
  minio_buckets:
    - name: logs
      policy: private
      versioning: enabled

    - name: backups
      policy: read-only
      versioning: enabled
      object_lock: false

    - name: uploads
      policy: read-only

    - name: analytics
      policy: private

    - name: tmp
      policy: write-only
  ```

* **Дополнительные переменные окружения**:
```yaml
  minio_server_env_extra: ""
```

* **Алиас для кластера**:
```yaml  
  minio_alias: "myminio"
```

URL для alias по умолчанию — указывает на первую ноду группы - имеено сюда будет обрашаться клиент при вызове mc ls {minio_alias }


---

## Команды для администрирования MinIO через mc

* **Задать алиас для клиента mc**:
Эти команды следует применить если мы подключаемся с хоста который не наастраивался этой ролью

  ```bash
  mc alias set <minio_alias> http://<host>:<minio_server_port> <minio_login> <minio_password>
  mc alias set myminio http://10.1.0.21:9091 minioadmin supersecret
  ```

* **Проверить список алиасов**:

  ```bash
  mc alias list
  ```

* **Проверить состояние кластера, дисков и узлов**:

  ```bash
  mc admin info <minio_alias>
   ```
 например

  ```bash
 mc admin info myminio
  ```

* **Список пользователей**:

  ```bash
  mc admin user list <minio_alias>
  ```

* **Список политик**:

  ```bash
  mc admin policy list <minio_alias>
  ```

* **Список всех бакетов**:

  ```bash
  mc ls <minio_alias>
  ```

* **Только имена бакетов**:

  ```bash
  mc ls <minio_alias> --json | jq -r '.key'
  ```

* **Информация о бакете**:

  ```bash
  mc ls <minio_alias>/<bucketname>
  ```

* **Проверка включенного versioning у бакета**:

  ```bash
  mc version <minio_alias>/<bucketname>
  ```

[![Quality Gate Status](http://5.188.141.236:8085/api/project_badges/measure?project=akelon-cb_ansible-minio_f1260ebf-9b4f-4fc7-ab16-8474c8977255&metric=alert_status&token=sqb_6ddeb4188462b0486e82eac765c70fa0d36dfa42)](http://5.188.141.236:8085/dashboard?id=akelon-cb_ansible-minio_f1260ebf-9b4f-4fc7-ab16-8474c8977255)
[![Maintainability Issues](http://5.188.141.236:8085/api/project_badges/measure?project=akelon-cb_ansible-minio_f1260ebf-9b4f-4fc7-ab16-8474c8977255&metric=software_quality_maintainability_issues&token=sqb_6ddeb4188462b0486e82eac765c70fa0d36dfa42)](http://5.188.141.236:8085/dashboard?id=akelon-cb_ansible-minio_f1260ebf-9b4f-4fc7-ab16-8474c8977255)
[![Security Issues](http://5.188.141.236:8085/api/project_badges/measure?project=akelon-cb_ansible-minio_f1260ebf-9b4f-4fc7-ab16-8474c8977255&metric=software_quality_security_issues&token=sqb_6ddeb4188462b0486e82eac765c70fa0d36dfa42)](http://5.188.141.236:8085/dashboard?id=akelon-cb_ansible-minio_f1260ebf-9b4f-4fc7-ab16-8474c8977255)