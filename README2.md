# Домашнее задание к занятию «Базовые объекты K8s»

### Цель задания

В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Pod с приложением и подключиться к нему со своего локального компьютера.

---

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).
2. Установленный локальный `kubectl`.
3. Редактор YAML-файлов с подключенным Git-репозиторием.

---

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Описание Pod и примеры манифестов](https://kubernetes.io).
2. [Описание Service](https://kubernetes.io).

---

### Задание 1. Создать Pod с именем hello-world

#### Условие задачи
1. Создать манифест (yaml-конфигурацию) Pod.
2. Использовать image — `gcr.io/kubernetes-e2e-test-images/echoserver:2.2`.
3. Подключиться локально к Pod с помощью `kubectl port-forward` и вывести значение (`curl` или в браузере).


### Задание 2. Создать Service и подключить его к Pod

#### Условие задачи
1. Создать Pod с именем `netology-web`.
2. Использовать image — `gcr.io/kubernetes-e2e-test-images/echoserver:2.2`.
3. Создать Service с именем `netology-svc` и подключить к `netology-web`.
4. Подключиться локально к Service с помощью `kubectl port-forward` и вывести значение (`curl` или в браузере).



# Решение 1. Создать Pod с именем hello-world

1. Создан YAML-манифест пода `hello-world` с образом `gcr.io/kubernetes-e2e-test-images/echoserver:2.2` ([hello-world.yaml](hw2/hello-world.yaml)).
2. Манифест применён в кластере командой `kubectl apply -f hello-world.yaml`.
3. Выполнен локальный проброс порта с помощью `kubectl port-forward pod/hello-world 8081:8080`, работа приложения проверена в браузере по адресу `http://localhost:8081` (получен ответ с `Hostname: hello-world`).

![скрин1](b1.png)
![скрин1](b2.png)

---

# Решение 2. Создать Service и подключить его к Pod

1. Создан манифест пода `netology-web` с меткой `app: netology-web` и образом `gcr.io/kubernetes-e2e-test-images/echoserver:2.2` ([netology-web.yaml](hw2/netology-web.yaml)).
2. Создан манифест сервиса `netology-svc`, настроенный на порт `80` (`targetPort: 8080`) с селектором `app: netology-web` ([netology-svc.yaml](hw2/netology-svc.yaml)).
3. Оба объекта применены командой `kubectl apply`, проверена автоматическая привязка `Endpoints` к IP-адресу пода (`kubectl get pods,svc,endpoints`).
4. Выполнен проброс порта к сервису командой `kubectl port-forward service/netology-svc 8082:80` и проверен ответ приложения в браузере по адресу `http://localhost:8082` (`Hostname: netology-web`).

![скрин2](b3.png)

