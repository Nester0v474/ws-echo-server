# ws-echo-server

Минимальный WebSocket echo-сервер на C++ (Boost.Asio / Beast) с инструкцией по деплою на Linux.

## Возможности

- WebSocket-сервер: возвращает клиенту каждое полученное сообщение (echo)
- Поддержка нескольких одновременных подключений
- Настраиваемый порт и число worker-потоков
- systemd unit для автозапуска на Ubuntu/Debian

## Требования

- C++17 компилятор (g++ 9+ или clang 10+)
- CMake 3.16+
- Boost 1.74+ (libboost-system-dev)

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install -y build-essential cmake libboost-system-dev
```

## Сборка

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Бинарник: `build/ws_echo_server`

## Запуск локально

```bash
./build/ws_echo_server 9002 2
```

Аргументы:
1. Порт (по умолчанию: 9002)
2. Число потоков (по умолчанию: 1)

## Тест

Установите [websocat](https://github.com/vi/websocat) или используйте браузерную консоль:

```bash
# websocat
websocat ws://127.0.0.1:9002
```

Введите текст — сервер вернёт то же сообщение.

## Деплой на Linux (VPS)

```bash
# 1. Скопировать проект на сервер
scp -r ws-echo-server user@your-server:/tmp/

# 2. На сервере: собрать и установить
ssh user@your-server
cd /tmp/ws-echo-server
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
sudo mkdir -p /opt/ws-echo-server/bin
sudo cp build/ws_echo_server /opt/ws-echo-server/bin/

# 3. systemd
sudo cp systemd/ws-echo-server.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable ws-echo-server
sudo systemctl start ws-echo-server
sudo systemctl status ws-echo-server
```

## Firewall (опционально)

```bash
sudo ufw allow 9002/tcp
sudo ufw reload
```

## nginx reverse proxy (опционально, для WSS)

```nginx
location /ws {
    proxy_pass http://127.0.0.1:9002;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
}
```

## Стек

C++17, Boost.Asio, Boost.Beast, CMake, Linux, systemd
