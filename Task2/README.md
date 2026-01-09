## Подготовка к запуску

### 1. Подготовка docker образа

1. Клонирование репозитория приложения:
   ```bash
   git clone https://github.com/yandex-practicum/scaletestapp.git
   cd scaletestapp
   ```
2. Сборка под архитектуру:
   ```bash
   docker build --platform linux/amd64 -t scaletestapp:local .
   ```
3. Загрузка образа в Minikube:
   ```bash
   minikube image load scaletestapp:local
   ```

### 2. Применение манифестов

1. Применить манифесты:
   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   kubectl apply -f hpa.yaml
   ```
1. Убедиться что все поды поднялись
   ```bash
   kubectl get pods
   ```

### 3. Тестирование масштабирования

1. Получить URL сервиса:
   ```bash
   minikube service scaletestapp-service --url
   ```
2. Запустить Locust для генерации нагрузки

```bash
locust
```

**Locust URL:** http://localhost:8089

3. Открыть Minikube dashboard:


```bash
minikube dashboard
```

### Результаты
Нагрузка

![image](img.png)

Логи HPA
```
Name:                                                     scaletestapp-hpa
Namespace:                                                default
Labels:                                                   <none>
Annotations:                                              <none>
CreationTimestamp:                                        Fri, 09 Jan 2026 21:16:27 +0300
Reference:                                                Deployment/scaletestapp
Metrics:                                                  ( current / target )
  resource memory on pods  (as a percentage of request):  75% (23764992) / 80%
Min replicas:                                             1
Max replicas:                                             10
Deployment pods:                                          2 current / 2 desired
Conditions:
  Type            Status  Reason              Message
  ----            ------  ------              -------
  AbleToScale     True    ReadyForNewScale    recommended size matches current size
  ScalingActive   True    ValidMetricFound    the HPA was able to successfully calculate a replica count from memory resource utilization (percentage of request)
  ScalingLimited  False   DesiredWithinRange  the desired count is within the acceptable range
Events:
  Type     Reason                        Age                  From                       Message
  ----     ------                        ----                 ----                       -------
  Warning  FailedGetScale                18m                  horizontal-pod-autoscaler  deployments/scale.apps "scaletestapp" not found
  Warning  FailedComputeMetricsReplicas  18m (x12 over 21m)   horizontal-pod-autoscaler  invalid metrics (1 invalid out of 1), first error is: failed to get memory resource metric value: failed to get memory utilization: unable to get metrics for resource memory: unable to fetch metrics from resource metrics API: the server could not find the requested resource (get pods.metrics.k8s.io)
  Warning  FailedGetResourceMetric       6m7s (x60 over 21m)  horizontal-pod-autoscaler  failed to get memory utilization: unable to get metrics for resource memory: unable to fetch metrics from resource metrics API: the server could not find the requested resource (get pods.metrics.k8s.io)
  Normal   SuccessfulRescale             66s                  horizontal-pod-autoscaler  New size: 2; reason: memory resource utilization (percentage of request) above target
```
