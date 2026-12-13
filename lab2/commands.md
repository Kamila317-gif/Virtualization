## docker --version
Docker version 29.10.1, build c48360f
## docker info
Client: Docker Engine - Community
 Version:    29.10.1
 Context:    default
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.39.1
    Path:     /usr/libexec/docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v5.8.1
    Path:     /usr/libexec/docker/cli-plugins/docker-compose
  model: Docker Model Runner (Docker Inc.)
    Version:  v1.2.10
    Path:     /usr/libexec/docker/cli-plugins/docker-model

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 29.10.1
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Logging Driver: json-file
 Cgroup Driver: systemd
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Swarm: inactive
 Runtimes: io.containerd.runc.v2 runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: b7a25261e029d68978bbf290df0a62fc819b3c51
 runc version: v1.5.3-0-g46365c62
 init version: de40ad0
 Security Options:
  apparmor
   Profile: default
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.8.0-151-generic
 Operating System: Ubuntu 24.04.5 LTS
 OSType: linux
 Architecture: x86_64
 CPUs: 3
 Total Memory: 4.559GiB
 Name: dev-machine
 ID: 43f5fec4-d17d-4b5b-a4ad-1f56ee133f53
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Experimental: false
 Insecure Registries:
  127.0.0.0/8
  ::1/128
 Live Restore Enabled: false
 Firewall Backend: iptables
  EnableUserlandProxy: true
  UserlandProxyPath: /usr/bin/docker-proxy

## Task 2
CONTAINER ID   IMAGE        COMMAND                  CREATED         STATUS         PORTS                                     NAMES
d1a8d07b5f50   nginx:1.30   "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   kamila-webserver
HTTP/1.1 200 OK
Server: nginx/1.30.9
Date: Sun, 13 Dec 2026 22:46:05 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Thu, 03 Dec 2026 15:17:00 GMT
Connection: keep-alive
ETag: "6b1187ec-380"
Accept-Ranges: bytes

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
## Task3
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS          PORTS                                     NAMES
8e34c459f9f5   mysql:8.4    "docker-entrypoint.s…"   2 minutes ago    Up 2 minutes    3306/tcp, 33060/tcp                       kamila-database
d1a8d07b5f50   nginx:1.30   "/docker-entrypoint.…"   17 minutes ago   Up 17 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   kamila-webserver
2026-12-13 22:57:03+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.13.1-1.el9 started.
2026-12-13 22:57:04+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
2026-12-13 22:57:04+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.13.1-1.el9 started.
2026-12-13 22:57:05+00:00 [Note] [Entrypoint]: Initializing database files
2026-12-13 22:57:31+00:00 [Note] [Entrypoint]: Database files initialized
2026-12-13 22:57:31+00:00 [Note] [Entrypoint]: Starting temporary server
2026-12-13 22:57:43+00:00 [Note] [Entrypoint]: Temporary server started.
'/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'

2026-12-13 22:58:03+00:00 [Note] [Entrypoint]: Stopping temporary server
2026-12-13 22:58:05+00:00 [Note] [Entrypoint]: Temporary server stopped

2026-12-13 22:58:05+00:00 [Note] [Entrypoint]: MySQL init process done. Ready for start up.

CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS                     PORTS                                     NAMES
a2d1cc3df972   fedora:43    "/bin/bash"              3 minutes ago    Exited (0) 2 minutes ago                                             kamila-os
8e34c459f9f5   mysql:8.4    "docker-entrypoint.s…"   11 minutes ago   Up 11 minutes              3306/tcp, 33060/tcp                       kamila-database
d1a8d07b5f50   nginx:1.30   "/docker-entrypoint.…"   26 minutes ago   Up 26 minutes              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   kamila-webserver
## Task 5
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS          PORTS                                     NAMES
05281a52aa6b   fedora:43    "sleep infinity"         5 minutes ago    Up 5 minutes                                              kamila-os-d
8e34c459f9f5   mysql:8.4    "docker-entrypoint.s…"   21 minutes ago   Up 21 minutes   3306/tcp, 33060/tcp                       kamila-database
d1a8d07b5f50   nginx:1.30   "/docker-entrypoint.…"   36 minutes ago   Up 36 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   kamila-webserver
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS                      PORTS                                     NAMES
05281a52aa6b   fedora:43    "sleep infinity"         5 minutes ago    Up 5 minutes                                                          kamila-os-d
a2d1cc3df972   fedora:43    "/bin/bash"              14 minutes ago   Exited (0) 12 minutes ago                                             kamila-os
8e34c459f9f5   mysql:8.4    "docker-entrypoint.s…"   22 minutes ago   Up 21 minutes               3306/tcp, 33060/tcp                       kamila-database
d1a8d07b5f50   nginx:1.30   "/docker-entrypoint.…"   37 minutes ago   Up 37 minutes               0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   kamila-webserver
Task 6
[
    {
        "Id": "d1a8d07b5f5022cfebd5db6a8c1cd36c02353ac79d5486fd6fe6c27ea98edddc",
        "Created": "2026-12-13T22:41:44.575519127Z",
        "Path": "/docker-entrypoint.sh",
        "Args": [
            "nginx",
            "-g",
            "daemon off;"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 3391,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2026-12-13T22:41:45.94064472Z",
            "FinishedAt": "0001-01-01T00:00:00Z"
        },
        "Image": "sha256:088bc2f2861b61e57216d337d36b6efc308f17946fb3fcbe547e0e809e562e03",
        "ResolvConfPath": "/var/lib/docker/containers/d1a8d07b5f5022cfebd5db6a8c1cd36c02353ac79d5486fd6fe6c27ea98edddc/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/d1a8d07b5f5022cfebd5db6a8c1cd36c02353ac79d5486fd6fe6c27ea98edddc/hostname",
        "HostsPath": "/var/lib/docker/containers/d1a8d07b5f5022cfebd5db6a8c1cd36c02353ac79d5486fd6fe6c27ea98edddc/hosts",
        "LogPath": "/var/lib/docker/containers/d1a8d07b5f5022cfebd5db6a8c1cd36c02353ac79d5486fd6fe6c27ea98edddc/d1a8d07b5f5022cfebd5db6a8c1cd36c02353ac79d5486fd6fe6c27ea98edddc-json.log",
        "Name": "/kamila-webserver",
        "RestartCount": 0,
        "Driver": "overlayfs",
        "Platform": "linux",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmorProfile": "docker-default",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {}
            },
            "NetworkMode": "bridge",
            "PortBindings": {
                "80/tcp": [
                    {
                        "HostIp": "",
                        "HostPort": "8080"
                    }
                ]
            },
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "ConsoleSize": [
                44,
                223
            ],
            "CapAdd": null,
            "CapDrop": null,
            "CgroupnsMode": "private",
            "Dns": null,
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "private",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "runc",
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": [],
            "BlkioDeviceReadBps": [],
            "BlkioDeviceWriteBps": [],
            "BlkioDeviceReadIOps": [],
            "BlkioDeviceWriteIOps": [],
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DeviceRequests": null,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": null,
            "OomKillDisable": null,
            "PidsLimit": null,
            "Ulimits": null,
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0,
            "MaskedPaths": [
                "/proc/acpi",
                "/proc/asound",
                "/proc/interrupts",
                "/proc/kcore",
                "/proc/keys",
                "/proc/latency_stats",
                "/proc/sched_debug",
                "/proc/scsi",
                "/proc/timer_list",
                "/proc/timer_stats",
                "/sys/devices/virtual/powercap",
                "/sys/firmware"
            ],
            "ReadonlyPaths": [
                "/proc/bus",
                "/proc/fs",
                "/proc/irq",
                "/proc/sys",
                "/proc/sysrq-trigger"
            ]
        },
        "Storage": {
            "RootFS": {
                "Snapshot": {
                    "Name": "overlayfs"
                }
            }
        },
        "Mounts": [],
        "Config": {
            "Hostname": "d1a8d07b5f50",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NGINX_VERSION=1.30.9",
                "NJS_VERSION=1.0.2",
                "NJS_RELEASE=1~trixie",
                "ACME_VERSION=0.4.2",
                "PKG_RELEASE=1~trixie",
                "DYNPKG_RELEASE=1~trixie"
            ],
            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],
            "Image": "nginx:1.30",
            "Volumes": null,
            "WorkingDir": "",
            "Entrypoint": [
                "/docker-entrypoint.sh"
            ],
            "Labels": {
                "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
            },
            "StopSignal": "SIGQUIT"
        },
        "NetworkSettings": {
            "SandboxID": "2da1891baaccebec0871e68919b56bf9888e79592cd80041136fb9644e8e61a1",
            "SandboxKey": "/var/run/docker/netns/2da1891baacc",
            "Ports": {
                "80/tcp": [
                    {
                        "HostIp": "0.0.0.0",
                        "HostPort": "8080"
                    },
                    {
                        "HostIp": "::",
                        "HostPort": "8080"
                    }
                ]
            },
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "DriverOpts": null,
                    "GwPriority": 0,
                    "NetworkID": "9926d923215d6f8b001ebcea56bf47d3ffc5a6c877b634617ef3da1137c1495e",
                    "EndpointID": "254e1fa4f32df1b438a4c039b3689d9ea95b6e5dfc555e03a6ff1e2081d36fdf",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "MacAddress": "16:d8:c0:f1:a2:91",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "DNSNames": null
                }
            }
        },
        "ImageManifestDescriptor": {
            "mediaType": "application/vnd.oci.image.manifest.v1+json",
            "digest": "sha256:c3f899dfd6a13c4ef53d4337cd87a0cef3f0cd8c908dd6f37ba72caefa06bfbe",
            "size": 2288,
            "annotations": {
                "com.docker.official-images.bashbrew.arch": "amd64",
                "org.opencontainers.image.base.digest": "sha256:ab3b3c8c5159eebfca4376430132d53c4d425f869c765ecbe47177a030da575d",
                "org.opencontainers.image.base.name": "debian:trixie-slim",
                "org.opencontainers.image.created": "2026-12-09T21:15:01Z",
                "org.opencontainers.image.revision": "0f97ccfcfb9b2c1947583e741d33ee2535953ffa",
                "org.opencontainers.image.source": "https://github.com/nginx/docker-nginx.git#0f97ccfcfb9b2c1947583e741d33ee2535953ffa:stable/debian",
                "org.opencontainers.image.url": "https://hub.docker.com/_/nginx",
                "org.opencontainers.image.version": "1.30.9"
            },
            "platform": {
                "architecture": "amd64",
                "os": "linux"
            }
        }
    }
]
running nginx:1.30
IMAGE        ID             DISK USAGE   CONTENT SIZE   EXTRA
fedora:43    f01112b9a1f1        272MB         70.9MB   U    
mysql:8.4    32e5836cf953        1.1GB          247MB   U    
nginx:1.30   088bc2f2861b        254MB         69.5MB   U    
## Task 7
kamila-webserver
kamila-database
kamila-os-d
IMAGE   ID             DISK USAGE   CONTENT SIZE   EXTRA
