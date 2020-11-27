---
title: How to set up a Firewall using firewalld on CentOS 8
created: '2020-11-24T10:55:49.726Z'
modified: '2020-11-25T05:52:13.618Z'
---

`firewalld`는 리눅스 커널 내 `nttables` 또는 `iptables` 패킷 필터링 시스템의 프론트엔드 역할을 하는 많은 리눅스 배포판에서 사용할 수 있는 방화벽 관리 솔루션이다.

## 전제 조건

- CentOS 8이 설치되어 실행 중인 서버가 존재
- `root` 또는 `sudo`가 가능한 사용자 로그인
- CentOS 8 설정이 필요한 경우는 [CentOS 8 용 초기 서버 설정 가이드](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-8) 참고

## firewalld 기본 개념
 
### Zone (영역)

<font color="darkpuple" size="3">`firewalld` 데몬은 영역 엔터티를 기준으로 규칙 그룹을 관리한다. 영역은 네트워크의 신뢰 수준에 따라서 허용되어야 하는 트래픽을 지정하는 규칙의 집합</font>이며, 네트워크 인터페이스는 방화벽이 허용하는 동작을 지시하기 위해 영역에 할당된다.

데스크탑과 같이 네트워크를 자주 사용하는 경우 환경에 따라 유연하게 적용하기 위한 방법을 제공하며, 공용 WIFI 네트워크에서는 엄격하게 적용하고 홈 네트워크에서는 유연하게 완화된 규칙을 적용하는 것과 같은 방식으로 활용이 가능하다.

네트워크 환경이 얼마나 동적인지와 상관없이 미리 정의된 각 영역별로 설정해 놓는다. 각 영역은 신뢰도가 가장 낮은 영역에서 높은 영역으로 아래와 같이 세분화되어 있다.

- **drop** : 가장 낮은 신뢰 수준 (높은 차단) 으로, 모든 수신 연결은 (inbound) 응답없이 삭제되며, 발신 연결만 (outbound) 가능하다.
- **block** : drop과 유사하지만 단순히 연결을 끊는 대신 `icmp-host-prohibited` 또는 `icmp-adm-prohibited` 메시지로 들어오는 요청을 거부한다.
- **public** : 신뢰할 수 없은 공용 네트워크를 의미하며, 다른 컴퓨터를 신뢰하지 않지만 사례별로 선택한 수신 연결을 허용할 수 있다.
- **external** : 방화벽을 게이트로 사용하는 경우의 외부 네트워크를 의미하며, NAT masquerading 용으로 구성되어 내부 네트워크는 비 공개로 유지되지만 연결할 수 있다.
- **internal** : 방화벽을 게이트로 사용하는 경우의 내부 네트워크를 의미하며, 상당히 신뢰할 수 있으며 몇 가지 추가 서비스를 사용할 수 있다.
- **dmz** : 다른 네트워크에 액세스할 수 없도록 격리된 DMZ 영역에 있는 머신에 사용되며, 특정 수신 연결만 허용된다.
- **work** : 작업 환경으로 네트워크의 모든 머신으로 신뢰할 수 있으며, 몇 가지 추가 서비스를 사용할 수 있다.
- **home** : 가정 환경으로 네트워크의 모든 머신으로 신뢰할 수 있으며, 몇 가지 추가 서비스를 사용할 수 있다.
- **trusted** : 네트워크의 모든 머신들을 신뢰하며 가장 개방적 (최소 차단)으로 드물게 사용해야 한다.

위의 규칙들에 네트워크 인터페이스를 가장 적합 영역에 할당해서 운영하게 된다.

> **참고**
> `Masquerading`은 리눅스의 네트워크 기능으로 상용 방화벽이나 네트워크 라우터에서 흔히 볼 수 있는 one-to-many 방식의 NAT (Network Address Traslation) 과 유사하다. 즉, REAL IP 하나로 가상 IP를 가지는 여러 대의 컴퓨터, 네트워크를 구성할 수 있다.

### Rule (규칙) 영구성

firewalld 에서 규칙을 현재의 실행 규칙 세트로 적용하거나 영구적으로 만들 수 있다. 규칙이 추가되거나 수정되면 **현재 실행 중인 방화벽에만 적용** 된다. 즉 다시 부팅하거나 firewalld 서비스를 다시 로드하게 되면 영구적인 내용만 유지된다.

대부분의 `firewall-cmd` 작업은 `--permanent` 옵션을 이용해서 영구적으로 적용이 가능하다.

```bash
# firewall-cmd --runtime-to-permanent
```

이런 런타임과 영구 구성의 분리는 활성화된 방화벽에서 규칙을 안전하게 테스트한 다음 문제가 있으면 다시 로드해서 다시 시작할 수 있는 장점을 제공한다.

## firewalld 설치 및 활성화

CentOS 8에 포함되어 일부 리눅스 배포판에 기본적으로 설치되지만, 직접 설치해야할 수도 있다.

```bash
$ sudo dnf -y install firewalld
```

설치한 후 firewalld 서비스를 활성화하고 서버를 재 부팅할 때 서비스가 시작될 수 있도록 설정한다.

```bash
$ sudo systemctl enable firewalld
$ sudo systemctl start firewalld
```

서버가 다시 시작되면 방화벽이 실행되고 네트워크 인터페이스가 구성한 영역에 배치되어야 하며, 영역에 설정된 규칙이 지정된다. 다음의 명령을 통해서 서비스가 실행 중이고 연결할 수 있는지 검증할 수 있다.

```bash
$ sudo firewall-cmd --state
running
```

## 현재 방화벽 규칙 확인

설정을 시작하기 전에 firewalld에서 제공하는 기본 환경과 규칙을 숙지해야 한다.

### 기본 값 확인

```bash
$ firewall-cmd --get-default-zone
public
```

현재 수정한 내용이 없고, 네트워크 인터페이스를 영역에 할당하지 않았으므로 결과인 public 영역이 현재 유일한 활성 영역이며 여기에 배정되어 있다.

```bash
$ firewall-cmd --get-active-zones
public
  interfaces: eth0
```

이제 public 영역에 할당된 규칙을 확인해 보도록 한다.

```bash
$ sudo firewalld-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: eth0
  sources:
  services: cockpit dhcpv6-client ssh
  ports:
  protocols:
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```

결과에서 활성 상태인 것과 네트워크 인터페이스가 배정되어 있는 것을 확인할 수 있다.그리고 DHCP 클라이언트 (IP 주소 할당용), SSH (원격 관리용) 및 Cockpit (웹 기반 콘솔)에 대한 트래픽을 허용하고 있는 것도 확인이 가능하다.

### 대체 영역 확인

사용 가능한 영역의 목록은 아래의 명령으로 확인 가능하다.

```bash
$ firewall-cmd --get-zones
block dmz drop external home internal public trusted work
```

`--zone=` 옵션으로 영역을 지정하고 `--list-all` 옵션을 통해서 지정한 영역과 관련된 구성 정보를 볼 수 있다.

```bash
$ sudo firewall-cmd --zone=home --list-all
home
  target: default
  icmp-block-inversion: no
  interfaces:
  sources:
  services: cockpit dhcpv6-client mdns samba-client ssh
  ports:
  protocols:
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```

`--list-all-zones` 옵션을 통해서 모든 영역의 구성 정보를 확인할 수 있다.

```bash
$ sudo firewall-cmd --list-all-zones | less
```

## 인터페이스를 위한 영역 선택

네트워크 인터페이스를 구성하지 않는한 방화벽이 시작될 때 각 인터페이스가 기본 영역으로 배치된다.


### 인터페이스 영역 변경

`--zone=` 옵션과 `--change-interface=` 옵션을 사용해서 세션 중에 영역 간에 인터페이스를 이동시킬 수 있다.

```bash
$ sudo firewall-cmd --zone=home --change-interface=eth0
```

> **주의**  
> 인터페이스를 새로운 영역으로 이동할 때마다 작동하는 서비스를 수정하고 있다는 것을 명심해야 한다. 예를 들어 SSH를 사용할 수 있는 home 영역으로 이동했고, 연결이 끊어지지 않아야 한다는 것을 의미한다. 다른 영역은 SSH 서비스가 활성화되어 있지 않기 때문에 다른 영역으로 이동하는 순간 현재 연결이 끊어져서 다시 연결을 하지 못할 수 있다.

활성 영역 정보를 통해서 이동이 성공했는지를 확인할 수 있다.

```bash
$ firewall-cmd --get-active-zones
```

### 기본 영역 조정

모든 인터페이스를 단일 영역에서 처리할 수 있도록 최상의 영역을 기본값으로 지정한 다음, 이를 구성에 사용하는 것이 가장 쉽고 적절하다.

`--set-default-zon=` 옵션을 통해서 기본 영역을 변경할 수 있다. 이렇게 처리하면 기본 영역을 사용하는 모든 인터페이스가 즉시 변경된다.

```bash
$ sudo firewall-cmd --set-default-zone=home
```

## 애플리케이션에 대한 규칙 설정

사용 가능하도록 할 애플리케이션 서비스에 대한 방화벽 예외를 정의하는 방법을 검토한다.

### 영역에 서비스 추가

가장 확실한 방법은 사용 중인 영역에 필요한 서비스 또는 포트를 추가하는 방법이다. `--get-services` 옵션을 사용해서 사용 가능한 서비스 정의 목록을 확인할 수 있다.

```bash
$ firewall-cmd --get-services
RH-Satellite-6 amanda-client amanda-k5-client amqp amqps apcupsd audit bacula bacula-client bb bgp bitcoin bitcoin-rpc bitcoin-testnet bitcoin-testnet-rpc bittorrent-lsd ceph ceph-mon cfengine cockpit condor-collector ctdb dhcp dhcpv6 dhcpv6-client distcc dns dns-over-tls docker-registry docker-swarm dropbox-lansync elasticsearch etcd-client etcd-server finger freeipa-4 freeipa-ldap freeipa-ldaps freeipa-replication freeipa-trust ftp ganglia-client ganglia-master git grafana gre high-availability http https imap imaps ipp ipp-client ipsec irc ircs iscsi-target isns jenkins kadmin kdeconnect kerberos kibana klogin kpasswd kprop kshell kube-apiserver ldap ldaps libvirt libvirt-tls lightning-network llmnr managesieve matrix mdns memcache minidlna mongodb mosh mountd mqtt mqtt-tls ms-wbt mssql murmur mysql nfs nfs3 nmea-0183 nrpe ntp nut openvpn ovirt-imageio ovirt-storageconsole ovirt-vmconsole plex pmcd pmproxy pmwebapi pmwebapis pop3 pop3s postgresql privoxy prometheus proxy-dhcp ptp pulseaudio puppetmaster quassel radius rdp redis redis-sentinel rpc-bind rsh rsyncd rtsp salt-master samba samba-client samba-dc sane sip sips slp smtp smtp-submission smtps snmp snmptrap spideroak-lansync spotify-sync squid ssdp ssh steam-streaming svdrp svn syncthing syncthing-gui synergy syslog syslog-tls telnet tentacle tftp tftp-client tile38 tinc tor-socks transmission-client upnp-client vdsm vnc-server wbem-http wbem-https wsman wsmans xdmcp xmpp-bosh xmpp-client xmpp-local xmpp-server zabbix-agent zabbix-server
```

> **참고**  
> `/usr/lib/firewalld/services` 디렉터리의 각 *.xml 파일에 서비스에 대한 정의들이 존재한다.  
> 아래는 SSH 서비스의 내용이다.  
> ```
> <?xml version="1.0" encoding="utf-8"?>
> <service>
>   <short>SSH</short>
>   <description>Secure Shell (SSH) is a protocol for logging into and executing commands on remote machines. It provides secure encrypted communications. If you plan on accessing your machine remotely via SSH over a firewalled interface, enable this option. You need the openssh-server package installed for this option to be useful.</description>
>   <port protocol="tcp" port="22"/>
> </service>
> ```

`--add-service=` 옵션을 이용해서 영역에 대한 서비스를 활성화할 수 있고, 기본 영역 또는 `--zone=` 옵션으로 대상 영역을 지정할 수도 있다. 기본적으로 현재 방화벽 세션에만 적용되므로 영구적으로 적용하기 위해서는 `--permanent` 옵션도 지정해 줘야 한다.

예를 들어 일반적인 HTTP 트래픽을 제공하는 웹 서버의 경우는 아래와 같이 공용 영역의 인터페이스에 대해서 트래픽을 일시적으로 허용할 수 있다.

```bash
$ sudo firewall-cmd --zone=public --add-service=http
```

기본 영역을 수정하는 경우는 `--zone=` 옵션을 생략할 수도 있으며, 아래 명령으로 처리가 성공했는지를 확인할 수 있다.

```bash
$ sudo firewall-cmd --zone=public --list-services
```

모든 작업이 정상적이라는 것이 확인되었다면 재 부팅 후에도 적용될 수 있도록 영구적으로 적용하는 방법은 아래와 같다.

```bash
$ sudo firewall-cmd --zone=public --add-service=http --permanent
```

또는 `--runtime-to-permanent` 옵션으로 실행 중인 상태의 방화벽 구성을 영구적으로 적용할 수도 있다.

```bash
$ sudo firewall-cmd --runtime-to-permanent
```

어떤 방법을 사용하던지 상관없이 영구적인 처리 여부는 `--permanent` 옵션과 `--list-services` 옵션을 사용해서 확인할 수 있다.

```bash
$ sudo firewall-cmd --zone=public --list-services --permanent
```

공개 영역에 HTTP 서비스를 추가했으므로 80 포트를 이용한 트래픽이 허용되며, 만일 SSL/TLS를 사용하는 경우라면 아래와 같이 현재 세션과 영구적인 처리를 해서 추가할 수 있다.

```bash
$ sudo firewall-cmd --zone=public --add-service=https
$ sudo firewall-cmd --zone=public --add-service=https --permanent
```

### 적절한 서비스를 이용할 수 없는 경우는?

방화벽 설치에 포함된 서비스는 액세스를 허용할 수 있는 일반적인 애플리케이션들이다. 그러나 이런 서비스가 요구 사항에 맞지 않는 시나리오일 수 있다.

**영역에 포트 열기**

특정 애플리케이션에 대한 지우너을 추가하는 가장 쉬운 방법은 해당 영역에 사용하는 포트를 추가하는 것으로 포트 또는 포트범위를 관련된 프로토콜과 함께 지정하면 된다.

예를 들어 애플리케이션이 5000 포트를 사용하고 TCP/UDP 프로토콜을 사용하는 경우라면 `--add-port=` 옵션으로 공용 영역에 임시로 추가할 수 있다.

```bash
$ sudo firewall-cmd --zone=public --add-port=5000/tcp
$ sudo firewall-cmd --zone=public --add-port=5000/udp
```

작업의 성공 여부는 `--list-ports` 옵션을 통해서 확인할 수 있다.

```bash
$ sudo firewall-cmd --zone=public --list-ports
```

범위인 경우는 시작과 끝 포트를 구분해서 순차적으로 지정할 수도 있다. 예를 들어 애플리케이션이 UDP 포트 4990 부터 4999 까지 사용하는 경우는 아래와 같이 지정하면 된다.

```bash
$ sudo firewall-cmd --zone=public --add-port=4990-4999/udp
```

영구적으로 적용하기 위해서는 아래의 명령을 사용하면 된다.

```bash
$ sudo firewall-cmd --zone=public --permanent --add-port=5000/tcp
$ sudo firewall-cmd --zone=public --permanent --add-port=4990-4999/udp
$ sudo firewall-cmd --zone=public --permanent --list-ports
```

### 서비스 정의

영역에 포트를 여는 것은 간단한 작업이지만 각 포트의 용도를 추적하기는 어렵다. 서버에서 서비스를 해제한 경우는 열러 있는 포트가 어떤 것인지? 계속 필요한 것인지 알 수가 없는 경우가 많으므로 이런 상황을 대비해서 서비스를 정의할 수 있다.

서비스는 연관된 이름과 설명이 있는 포트의 모음으로 서비스를 이용하는 것이 관리적으로 쉽지만 선행작업으로 `/usr/lib/forewalld/services` 디럭터리에 있는 서비스를 방화벽이 비 표준 정의를 찾는 디렉터리인 `/etc/firewalld/services` 로 복사해서 설정하는 것이다.

예를 들어 SSH 서비스를 예로 example 서비스를 구성하는 경우라면 우선 서비스를 아래와 같이 복사한다.

```bash
$ sudo cp /usr/lib/firewalld/services/ssh.xml /etc/firewalld/services/example.xml
```

이제 복사된 example.xml 파일에 서비스와 관련돈 정보를 추가 또는 수정하면 된다.

```bash
$ sudo vi /etc/firewalld/services/example.xml
```

아래와 같이 내용을 조정하면 된다.

```
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>SSH</short>
  <description>Secure Shell (SSH) is a protocol for logging into and executing commands on remote machines. It provides secure encrypted communications. If you plan on accessing your machine remotely via SSH over a firewalled interface, enable this option. You need the openssh-server package installed for this option to be useful.</description>
  <port protocol="tcp" port="22"/>
</service>
```

위는 실제 사용하는 SSH 서비스에 대한 내용이므로 아래 항목들의 값을 조정해 줘야 한다.

- **<short>** : 사람이 이해할 수 있도록 지정하는 서비스 명이며 맞게 수정하면 된다.
- **<port>** : 서비스와 관련된 실제 사용되는 내용으로 필요한 만큼 지정하면 된다.

아래는 샘플로 작성한 내용이다.

```
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>Example Service</short>
  <description>This is just an example service. It probably shouldn't be used on a real system.</description>
  <port protocol="tcp" port="7777"/>
  <port protocol="udp" port="8888"/>
</service>
```

새로 작성한 서비스를 액세스하기 위해서는 방화벽을 다시 로드하면 된다.

```bash
$ sudo firewall-cmd --relaod
```

서비스가 제대로 등록되었는지 확인한다.

```bash
$ firewall-cmd --get-services
```

## 영역 만들기

기본 정의되어 있는 영역들만으로도 충분하지만 영역을 새로 만들 수도 있다. 예를 들어 웹 서버용으로 활용하기 위해 `publicweb`이라는 영역을 만들고 사설 네트워크에서 제공하는 DNS 서비스에 대해 다른 영역을 `privateDNS` 라는 이름으로 영역을 구성할 수 있다.

영역을 추가하는 경우는 영구적인 방화벽 구성에 추가해야 한다. 그리고 다시 로드해서 실행 중인 세션에 적용할 수 있다.

```bash
$ sudo firewall-cmd --permanent --new-zone=publicweb
$ sudo firewall-cmd --permanent --new-zone=privateDNS
```

영구 구성에 제대로 생성되었는지 확인한다.

```bash
$ sudo firewall-cmd --permanent --get-zones
```

생성은 되었지만 아직 런타임 방화벽에서는 사용할 수 없다.

```bash
$ firewall-cmd --get-zones
```

방화벽을 다시 로드해서 새로운 영역이 활성 런타임으로 구성될 수 있도록 해야 한다.

```bash
$ sudo firewall-cmd --reload
$ firewall-cmd --get-zones
```

이제 새로운 영역인 publicweb에 서비스와 포트를 할당할 수 있다.

```bash
$ sudo firewall-cmd --zone=publicweb --add-service=ssh
$ sudo firewall-cmd --zone=publicweb --add-service=http
$ sudo firewall-cmd --zone=publicweb --add-service=https
$ sudo firewall-cmd --zone=publicweb --list-all
```

동일한 방식으로 privateDNS에도 서비스를 추가할 수 있다.

```bash
$ sudo firewall-cmd --zone=privateDNS --add-service=dns
$ sudo firewall-cmd --zone=privateDNS --list-all
```

이제 인터페이스를 새로운 영역으로 배정해서 테스트를 하고 영구적으로 적용할 수 있다.

```bash
$ sudo firewall-cmd --zone=publicweb --change-interface=eth0
$ sudo firewall-cmd --zone=privateDNS --change-interface=eth1
$ sudo firewall-cmd --runtime-to-permanent
```

방화벽을 다시 로드해서 변경사항을 테스트 한다.

```bash
# 다시 로드
$ sudo firewall-cmd --reload

# 영역할당 확인
$ firewall-cmd --get-active-zones

# 서비스를 사용할 수 있는지 확인
$ sudo firewall-cmd --zone=publicweb --list-services
$ sudo firewall-cmd --zone=privateDNS --list-services
```

새로운 영역을 만들고 설정했으므로 이를 기본 값으로 만들기 위해서는 `--set-default-zone=` 옵션을 사용한다.

```bash
$ sudo firewall-cmd --set-default-zone=publicweb
```

## 결론

실전에서는 방화벽으로 인해 많은 문제들이 발생하며, 보안상으로도 중요도가 높다. 따라서 firewalld 서비스를 관리하는 방법을 잘 이해하고 있어야 한다.

firewalld 서비를 이용하면 네트워크 환경을 고려해서 다음과 같은 작업들이 가능하다.

- 유지 관리 가능한 규칙 및 규칙 집합을 민들 수 있다.
- 영역을 통해서 서로 다른 방화벽 정책간의 전환을 원할하게 수행할 수 있다.
- 포트 관리를 추상적인 서비스로 관리할 수 있다.

좀 더 자세한 내용은 [공식 firewalld 문서](https://firewalld.org/documentation/)을 참고하면 된다.


## 참고 자료

- [How to set up a Firewall using firewalld on CentOS 8](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-8)
