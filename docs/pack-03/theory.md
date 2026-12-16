# Теория пака 03 — Go и System Design
- Go: переменные и типы, слайсы и мапы (и их внутреннее устройство), struct и методы
- Интерфейсы: неявная реализация, композиция вместо наследования, пустой интерфейс
- Горутины и каналы: модель CSP, `select`, воркер-пулы, race detector (`go test -race`)
- Ошибки и стиль: `if err != nil`, оборачивание ошибок, `defer`, где уместна паника, а где — ошибка
- System Design (HLD): QPS и оценка нагрузки, load balancing, кэширование и инвалидация, шардирование, репликация и консенсус, очереди сообщений
- Low Level Design (LLD): SOLID, базовые паттерны (Strategy, Factory, Observer), machine coding: rate limiter, circuit breaker, thread pools
- Связь со стендом: Prometheus, Kubernetes, Terraform и Helm написаны на Go — их исходники теперь можно читать
