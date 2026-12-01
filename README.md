# RHCSA Lab (EX200) — Vagrant/VirtualBox 실습 환경

RHCSA v9 덤프 25개 task를 연습하기 위한 2노드 랩.
1개 박스(rhcsa-node) + Vagrantfile로 node1/node2를 배포하며,
node2의 서버 역할(NFS/Containerfile)은 provisioning이 자동 구성합니다.

## 구성

| VM | 역할 | IP | 디스크 | RAM |
|---|---|---|---|---|
| node1 | 덤프 Node 1 (1-1 ~ 1-19) | 172.17.29.11 | OS 20GB + 연습용 2GB | 2048MB |
| node2 | 덤프 Node 2 (2-1 ~ 2-6) + NFS/Containerfile 서버 | 172.17.29.12 | OS 20GB + 연습용 2GB | 2048MB |

- OS: Rocky 9 (미니멀) — 필요 패키지는 실습 중 dnf로 설치 (그 자체가 연습)
- 계정: `admin`/`admin` (wheel, NOPASSWD), `vagrant`/`vagrant` (Vagrant SSH)
- root 비밀번호: `rocky` (task 2-1 리셋 연습용)
- 네트워크: NIC1 = NAT(인터넷), NIC2 = 호스트전용(172.17.29.0/24)
- VirtualBox 그룹: /rhcsa-lab

## 요구 사항

- VirtualBox 7.x, Vagrant 2.4+
- RAM 여유 8GB 이상 (권장 16GB)
- 인터넷 연결 (node2 첫 up 때 provision이 dnf로 lvm2/httpd 설치)

## 설치 방법

```powershell
mkdir C:\rhcsa-lab
cd C:\rhcsa-lab

# 1. Release에서 rhcsa-node.box + Vagrantfile 다운로드
gh release download v1.1-rhcsa --repo angleshot/rhcsa-lab

# 2. 박스 등록
vagrant box add rhcsa-node rhcsa-node.box

# 3. 실행 (첫 up 시 node2 provision 포함, 5~10분)
vagrant up
vagrant status    # node1, node2 running 확인
```

## 접속 방법

```powershell
vagrant ssh node1     # vagrant 계정으로 접속 (NAT 포트포워딩)
vagrant ssh node2
```

VM 내부에서:
```bash
su - admin            # 비밀번호 admin
```

node1의 task 1-1(네트워크 설정)을 완료한 후부터는 PC에서 직접:
```powershell
ssh admin@172.17.29.11
ssh admin@172.17.29.12
```

## node2 provision이 구성하는 것 (task 1-8/1-17 재료)

- NFS 서버: `/rhome/remoteuser1` export (remoteuser1, UID 10001, 비번 flectrag)
- httpd: `http://172.17.29.12/Containerfile` 서빙 (task 1-17의 classroom 역할)

## node1에 미리 준비된 것 (시험 사전조건 재현)

- httpd 서빙 중 (80포트, /var/www/html에 테스트 HTML) — task 1-3용
- words 패키지 (/usr/share/dict/words) — task 1-10용
- podman + walhalla 계정 + /opt/file, /opt/processed — task 1-17/1-18용
- remoteuser1 계정 (UID 10001, 홈 미생성) — task 1-8용
- nfs-utils (autofs 클라이언트용)

## 실습 시작

1. `vagrant ssh node1` → 덤프 1-1 네트워크 설정부터
2. 1-1 완료 후 PC에서 `ssh admin@172.17.29.11`
3. 각 task 끝날 때마다 덤프의 [검증] 명령으로 셀프 채점
4. task 2-1(GRUB root 비밀번호 리셋) 등 시스템을 건드리는 연습 후에는
   VirtualBox 스냅샷 복구 권장

## 자주 겪는 문제

| 증상 | 해결 |
|---|---|
| vagrant ssh 인증 실패 무한재시도 | 박스 손상 — box remove 후 재다운로드/재등록 |
| node2 provision 실패 (dnf) | NAT 인터넷 확인 후 `vagrant provision node2` |
| node1에 ssh admin@172.17.29.11 안 됨 | 정상 — task 1-1 완료 전까지는 `vagrant ssh node1` 사용 |
| disk_nodeX.vdi already exists | disks/ 폴더의 해당 vdi 삭제 후 `vagrant up` |
| GUI 창 안 뜸 | Vagrantfile의 `vb.gui = true` 확인 (헤드리스 크래시 PC는 필수) |
| hostonly IP 충돌 | 172.17.29.0/24를 쓰는 다른 랩(RHCE 등) VM 전원 off |

## 박스 업데이트 (기존 사용자)

```powershell
cd C:\rhcsa-lab
vagrant destroy -f
vagrant box remove rhcsa-node
gh release download v1.1-rhcsa --repo angleshot/rhcsa-lab --clobber
vagrant box add rhcsa-node rhcsa-node.box
vagrant up
```
