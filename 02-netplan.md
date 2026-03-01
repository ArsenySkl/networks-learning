# ИНСТРУМЕНТЫ ПЕРСИСТЕНТНОГО УПРАВЛЕНИЯ СЕТЬЮ

Скрипты ifupdown
• Управляются в /etc/network/interfaces
• ifup, ifdown – скрипты включения и выключения интерфейсов
• ifreload – актуализация интерфейсов на основе данных в файле
конфигурации
Netplan – рендерер конфигурации
• Управляются в /etc/netplan/
• Поддерживаемые сервисы:
o NetworkManager
o Systemd-networkd

# Netplan

- Файлы конфигурации: /etc/netplan/
- Описывается в формате: yaml

```yaml
network:
    version: 2
Тип интерфейса:
    Имя интерфейса:
        Параметр: значение
```

# NETPLAN КОМАНДЫ
`netplan generate` – создать конфигурацию для сервиса
`netplan apply` – создать конфигурацию и применить её
`netplan try`– создать конфигурацию и проверить её, применить только при подтверждении администратором. По умолчанию отменится операция после 2х минут.


### Пример_реальной_конфигурации:

```yaml
network:
  version: 2
  nm-devices:
    NM-9601a09d-5119-42f6-8464-a866dcde2ffe:
      renderer: NetworkManager
      networkmanager:
        uuid: "9601a09d-5119-42f6-8464-a866dcde2ffe"
        name: "openvpn-user-3"
        passthrough:
          connection.type: "vpn"
          connection.autoconnect: "false"
          connection.permissions: "user:arseny:;"
          vpn.auth: "SHA256"
          vpn.ca: "/home/arseny/.cert/nm-openvpn/openvpn-user-3-ca.pem"
          vpn.cert: "/home/arseny/.cert/nm-openvpn/openvpn-user-3-cert.pem"
          vpn.cert-pass-flags: "0"
          vpn.cipher: "AES-128-GCM"
          vpn.connection-type: "tls"
          vpn.dev: "tun"
          vpn.key: "/home/arseny/.cert/nm-openvpn/openvpn-user-3-key.pem"
          vpn.remote: "88.218.68.124:53607"
          vpn.remote-cert-tls: "server"
          vpn.tls-cipher: "TLS-ECDHE-ECDSA-WITH-AES-128-GCM-SHA256"
          vpn.tls-crypt: "/home/arseny/.cert/nm-openvpn/openvpn-user-3-tls-crypt.pem"
          vpn.tls-version-min: "1.2"
          vpn.verify-x509-name: "name:server_jCBVTknSJFawzFe8"
          vpn.service-type: "org.freedesktop.NetworkManager.openvpn"
          ipv4.method: "auto"
          ipv6.addr-gen-mode: "default"
          ipv6.method: "auto"
          proxy._: ""
```
