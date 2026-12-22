# Домашнее задание к занятию «Сетевое взаимодействие в Kubernetes» - Нугаев Алексей

### Примерное время выполнения задания

120 минут

### Цель задания

Научиться настраивать доступ к приложениям в Kubernetes:
- Внутри кластера через **Service** (ClusterIP, NodePort).
- Снаружи кластера через **Ingress**.

Это задание поможет вам освоить базовые принципы сетевого взаимодействия в Kubernetes — ключевого навыка для работы с кластерами.
На практике Service и Ingress используются для доступа к приложениям, балансировки нагрузки и маршрутизации трафика. Понимание этих механизмов поможет вам упростить управление сервисами в рабочих окружениях и снизит риски ошибок при развёртывании.

------

## **Подготовка**
### **Чеклист готовности**
- Установлен Kubernetes (MicroK8S, Minikube или другой).
- Установлен `kubectl`.
- Редактор для YAML-файлов (VS Code, Vim и др.).

------

### Инструменты, которые пригодятся для выполнения задания

1. [Инструкция](https://microk8s.io/docs/getting-started) по установке MicroK8S.
2. [Инструкция](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download) по установке Minikube. 
3. [Инструкция](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)по установке kubectl.
4. [Инструкция](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools) по установке VS Code

### Дополнительные материалы, которые пригодятся для выполнения задания

1. [Описание](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) Deployment и примеры манифестов.
2. [Описание](https://kubernetes.io/docs/concepts/services-networking/service/) Описание Service.
3. [Описание](https://kubernetes.io/docs/concepts/services-networking/ingress/) Ingress.
4. [Описание](https://github.com/wbitt/Network-MultiTool) Multitool.

------

## **Задание 1: Настройка Service (ClusterIP и NodePort)**
### **Задача**
Развернуть приложение из двух контейнеров (`nginx` и `multitool`) и обеспечить доступ к ним:
- Внутри кластера через **ClusterIP**.
- Снаружи через **NodePort**.

### **Шаги выполнения**
1. **Создать Deployment** с двумя контейнерами:
   - `nginx` (порт `80`).
   - `multitool` (порт `8080`).
   - Количество реплик: `3`.
2. **Создать Service типа ClusterIP**, который:
   - Открывает `nginx` на порту `9001`.
   - Открывает `multitool` на порту `9002`.
3. **Проверить доступность** изнутри кластера:
```bash
 kubectl run test-pod --image=wbitt/network-multitool --rm -it -- sh
 curl <service-name>:9001 # Проверить nginx
 curl <service-name>:9002 # Проверить multitool
```
4. **Создать Service типа NodePort** для доступа к `nginx` снаружи.
5. **Проверить доступ** с локального компьютера:
```bash
 curl <node-ip>:<node-port>
   ```
 или через браузер.

### **Что сдать на проверку**
- Манифесты:
  - `deployment-multi-container.yaml`
  - `service-clusterip.yaml`
  - `service-nodeport.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

---
## **Задание 2: Настройка Ingress**
### **Задача**
Развернуть два приложения (`frontend` и `backend`) и обеспечить доступ к ним через **Ingress** по разным путям.

### **Шаги выполнения**
1. **Развернуть два Deployment**:
   - `frontend` (образ `nginx`).
   - `backend` (образ `wbitt/network-multitool`).
2. **Создать Service** для каждого приложения.
3. **Включить Ingress-контроллер**:
```bash
 microk8s enable ingress
   ```
4. **Создать Ingress**, который:
   - Открывает `frontend` по пути `/`.
   - Открывает `backend` по пути `/api`.
5. **Проверить доступность**:
```bash
 curl <host>/
 curl <host>/api
   ```
 или через браузер.

### **Что сдать на проверку**
- Манифесты:
  - `deployment-frontend.yaml`
  - `deployment-backend.yaml`
  - `service-frontend.yaml`
  - `service-backend.yaml`
  - `ingress.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

---
## Шаблоны манифестов с учебными комментариями
### **1. Deployment (nginx + multitool)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: # ПРИМЕР: "multi-container-app"
spec:
  replicas: # ЗАДАНИЕ: Укажите количество реплик
  selector:
    matchLabels:
      app: # ДОПОЛНИТЕ: Метка для селектора
  template:
    metadata:
      labels:
        app: # ПОВТОРИТЕ метку из selector.matchLabels
    spec:
      containers:
 - name: # ЗАДАНИЕ: Название первого контейнера
        image: nginx
        ports:
 - containerPort: 80
 - name: multitool
        image: wbitt/network-multitool
        ports:
 - containerPort: 8080
        env:
 - name: HTTP_PORT
          value: "8080" # КЛЮЧЕВОЙ МОМЕНТ: Порт должен совпадать с containerPort
```
### **2. Ingress (для frontend и backend)**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: # ЗАДАНИЕ: Придумайте имя, допустим example-ingress
  annotations:  # ВАЖНО: Эта аннотация нужна для rewrite правил
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
 - http:
      paths:
 - path: /
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя frontend Service
            port:
              number: 80
 - path: /api # КЛЮЧЕВОЙ ПУТЬ: API endpoint
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя backend Service
            port:
              number: 80
```
---

## **Правила приёма работы**
1. Домашняя работа оформляется в своём Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl` и скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.

## **Критерии оценивания задания**
1. Зачёт: Все задачи выполнены, манифесты корректны, есть доказательства работы (скриншоты).
2. Доработка (на доработку задание направляется 1 раз): основные задачи выполнены, при этом есть ошибки в манифестах или отсутствуют проверочные скриншоты.
3. Незачёт: работа выполнена не в полном объёме, есть ошибки в манифестах, отсутствуют проверочные скриншоты. Все попытки доработки израсходованы (на доработку работа направляется 1 раз). Этот вид оценки используется крайне редко.

## **Срок выполнения задания**  
1. 5 дней на выполнение задания.
2. 5 дней на доработку задания (в случае направления задания на доработку).



### Решение 1

* Настройка Service (ClusterIP и NodePort)

1. В папке ~/kuber-homeworks/hw4 создал Deployment (deployment-multi-container.yaml) с именем multi-container-app и 3 репликами. В каждом поде запустил два контейнера: nginx на порту 80 и wbitt/network-multitool на порту 8080 (переменная HTTP_PORT="8080", чтобы порты в одном поде не конфликтовали).
2. Создал Service типа ClusterIP (service-clusterip.yaml) с именем multi-container-clusterip и именованными портами: 9001 направил на порт 80 (nginx), а 9002 — на порт 8080 (multitool).
3. Создал Service типа NodePort (service-nodeport.yaml) с именем nginx-nodeport, который вывел порт 80 контейнера nginx наружу через порт ноды 30080.
4. Применил все три манифеста через kubectl apply -f ... и дождался статуса 2/2 Running у всех трёх подов.
5. Проверил работу внутри кластера из временного пода test-pod (wbitt/network-multitool): curl multi-container-clusterip:9001 вернул страницу Welcome to nginx!, а curl multi-container-clusterip:9002 — ответ WBITT Network MultiTool.
6. Узнал IP ноды aubox (10.10.13.210) командой kubectl get nodes -o wide и открыл http://10.10.13.210:30080 в браузере — загрузилась страница Welcome to nginx!.

![скрин 1](d1.png)
![скрин 2](d2.png)
![скрин 3](d3.png)

**Файлы манифестов к Заданию 1:**
* [deployment-multi-container.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/deployment-multi-container.yaml)
* [service-clusterip.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/service-clusterip.yaml)
* [service-nodeport.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/service-nodeport.yaml)



### Решение 2

1. Включил Ingress-контроллер командой microk8s enable ingress.
2. В папке ~/kuber-homeworks/hw4 создал Deployment (deployment-frontend.yaml) и Service (service-frontend.yaml, имя frontend-svc, тип ClusterIP, порт 80) с образом nginx:latest.
3. Создал Deployment (deployment-backend.yaml) и Service (service-backend.yaml, имя backend-svc, тип ClusterIP, порт 80) с образом wbitt/network-multitool.
4. Так как в MicroK8s 1.35 в качестве Ingress-контроллера используется Traefik, а multitool отдаёт страницу в корне /, в ingress.yaml описал Middleware (traefik.io/v1alpha1, имя strip-api-prefix) с stripPrefix для /api и два Ingress с ingressClassName: public: frontend-ingress на путь / (в frontend-svc:80) и backend-ingress на путь /api (в backend-svc:80) с аннотацией traefik.ingress.kubernetes.io/router.middlewares: default-strip-api-prefix@kubernetescrd.
5. Применил манифесты через kubectl apply -f ... и проверил работу в браузере по IP ноды 10.10.13.210: путь / открыл Welcome to nginx!, а путь /api — ответ WBITT Network MultiTool от пода backend-6fd57d9f94-659mx (10.1.86.211).

![скрин 4](d4.png)
![скрин 5](d5.png)
![скрин 6](d6.png)
![скрин 7](d7.png)

**Файлы манифестов к Заданию 2:**
* [deployment-frontend.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/deployment-frontend.yaml)
* [ingress.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/ingress.yaml)
* [service-frontend.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/service-frontend.yaml)
* [deployment-backend.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/deployment-backend.yaml)
* [service-backend.yaml](https://github.com/1985devops/kuber-homeworks/blob/main/hw4/service-backend.yaml)

