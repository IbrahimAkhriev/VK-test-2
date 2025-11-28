# ClickHouse Single Node Deployment (Kubernetes)

Это простое техническое решение для развёртывания **одиночного
экземпляра ClickHouse** в Kubernetes с параметризацией версии и
пользователей.

## Стек

-   **Kubernetes**
-   **StatefulSet**
-   **PVC (PersistentVolumeClaim)**
-   **Secret** для хранения users.xml
-   **Service (ClusterIP)**

------------------------------------------------------------------------

## Что реализовано

1.  **Single-node ClickHouse** в Kubernetes через StatefulSet.\
2.  **Параметризация версии ClickHouse** --- в файле `values.yaml`
    задаётся версия образа.\
3.  **Параметризация пользователей и паролей** --- список пользователей
    описан в `values.yaml`, а Secret генерирует `users.xml` для
    ClickHouse.\
4.  **Конфигурация вынесена в отдельные YAML-файлы** и легко
    изменяется.\
5.  **Хранение данных** обеспечивается PVC через `volumeClaimTemplates`.

------------------------------------------------------------------------

## Структура

    k8s/
      clickhouse-statefulset.yaml
      clickhouse-service.yaml
      clickhouse-users-secret.yaml
    values.yaml
    README.md

------------------------------------------------------------------------

## Как работает

-   Версия ClickHouse задаётся параметром в `values.yaml` и используется
    в `clickhouse-statefulset.yaml`.\
-   Пользователи из `values.yaml` попадают в `users.xml`, который
    хранится в Secret (`clickhouse-users-secret.yaml`).\
-   Secret монтируется в контейнер в `/etc/clickhouse-server/users.d/`,
    и ClickHouse подхватывает пользователей при старте.\
-   StatefulSet создаёт Pod и PVC (`data-clickhouse-0`) для хранения
    данных.\
-   Service открывает порты 8123 (HTTP) и 9000 (native protocol).

------------------------------------------------------------------------

## Развертывание

``` bash
kubectl apply -f k8s/
```

Проверка:

``` bash
kubectl get pods
kubectl port-forward svc/clickhouse 9000:9000 8123:8123
```

Проверка запросов:

``` bash
kubectl exec -it clickhouse-0 -- clickhouse-client --user=user06 --password=1234 --query="SELECT 1"
```

------------------------------------------------------------------------

## Параметры

Файл `values.yaml`:

``` yaml
clickhouseVersion: "23.8"

users:
  - name: "app_user"
    password: "1234"
  - name: "readonly"
    password: "readonly_password"
```

------------------------------------------------------------------------

## Итог

Реализовано простое и понятное решение:\
- одиночный ClickHouse,\
- параметризация версии,\
- параметризация пользователей,\
- хранение конфигов через Secret,\
- хранение данных через PVC,\
- чистые и раздельные YAML-манифесты.
