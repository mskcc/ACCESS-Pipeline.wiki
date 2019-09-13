Node types:
```
ja
jb
jx
jy
u
x
s

one offs:
jc
t
```

Example command to clear out files left in scratch for your user:
```
for node in u36.cbio.private x31.cbio.private u09.cbio.private u01.cbio.private f02.cbio.private u32.cbio.private jx10.cbio.private s01.cbio.private w01.cbio.private x29.cbio.private x22.cbio.private s07.cbio.private s17.cbio.private x28.cbio.private x23.cbio.private u21.cbio.private u19.cbio.private s20.cbio.private x34.cbio.private u31.cbio.private u35.cbio.private s06.cbio.private jx12.cbio.private u13.cbio.private x24.cbio.private u24.cbio.private s14.cbio.private u15.cbio.private juno.cbio.private u27.cbio.private u17.cbio.private u25.cbio.private s12.cbio.private x27.cbio.private u18.cbio.private jx18.cbio.private u16.cbio.private s05.cbio.private u34.cbio.private jx14.cbio.private jx19.cbio.private s16.cbio.private u23.cbio.private e06.cbio.private x32.cbio.private s18.cbio.private u28.cbio.private s09.cbio.private x21.cbio.private u07.cbio.private w01-head.cbio.private jx16.cbio.private u29.cbio.private e02.cbio.private u20.cbio.private u12.cbio.private s08.cbio.private s04.cbio.private f01.cbio.private t02.cbio.private s13.cbio.private u03.cbio.private s19.cbio.private x30.cbio.private jx13.cbio.private jx20.cbio.private s11.cbio.private s03.cbio.private u11.cbio.private u02.cbio.private u05.cbio.private jx01.cbio.private s15.cbio.private s21.cbio.private selene.cbio.private jx15.cbio.private jx17.cbio.private x26.cbio.private u06.cbio.private s10.cbio.private x25.cbio.private s02.cbio.private u04.cbio.private x33.cbio.private u08.cbio.private u30.cbio.private u10.cbio.private ja05.cbio.private ja02.cbio.private ja03.cbio.private ja10.cbio.private ja07.cbio.private ja04.cbio.private ja08.cbio.private ju14.cbio.private jy02.cbio.private jy03.cbio.private jy01.cbio.private; do echo $node;
	ssh $node find /scratch -user johnsoni -delete 2>1 | grep -v denied; \
done
```

#### More concise:
```
✘ johnsoni@luna  ~  for node in `arp -a | cut -d' ' -f 1 | grep cbio.private`; do echo $node;
ssh $node find /scratch -user johnsoni -delete 2>1 | grep -v denied; \
done
```

List of nodes 
```
u36.cbio.private
x31.cbio.private
u09.cbio.private
u01.cbio.private
jy02.cbio.private
ika.cbio.private
ceto.cbio.private
f02.cbio.private
u32.cbio.private
jx10.cbio.private
jy03.cbio.private
s01.cbio.private
w01.cbio.private
x29.cbio.private
x22.cbio.private
s07.cbio.private
s17.cbio.private
x28.cbio.private
x23.cbio.private
u21.cbio.private
u19.cbio.private
s20.cbio.private
x34.cbio.private
u31.cbio.private
u35.cbio.private
s06.cbio.private
jx12.cbio.private
u13.cbio.private
x24.cbio.private
u24.cbio.private
s14.cbio.private
u15.cbio.private
juno.cbio.private
u27.cbio.private
u17.cbio.private
u25.cbio.private
s12.cbio.private
x27.cbio.private
u18.cbio.private
jx18.cbio.private
u16.cbio.private
s05.cbio.private
u34.cbio.private
jx14.cbio.private
jx19.cbio.private
s16.cbio.private
u23.cbio.private
e06.cbio.private
x32.cbio.private
s18.cbio.private
u28.cbio.private
s09.cbio.private
x21.cbio.private
u07.cbio.private
w01-head.cbio.private
jx16.cbio.private
u29.cbio.private
e02.cbio.private
u20.cbio.private
u12.cbio.private
s08.cbio.private
s04.cbio.private
f01.cbio.private
t02.cbio.private
s13.cbio.private
u03.cbio.private
s19.cbio.private
x30.cbio.private
jx13.cbio.private
jx20.cbio.private
s11.cbio.private
s03.cbio.private
u11.cbio.private
u02.cbio.private
u05.cbio.private
jx01.cbio.private
s15.cbio.private
s21.cbio.private
selene.cbio.private
jx15.cbio.private
jx17.cbio.private
x26.cbio.private
u06.cbio.private
s10.cbio.private
x25.cbio.private
s02.cbio.private
u04.cbio.private
x33.cbio.private
u08.cbio.private
u30.cbio.private
u10.cbio.private
```

### Nodes not able to connect to
No access:
```
bic.cbio.private
johnsoni@bic.cbio.private's password:
johnsoni@bic.cbio.private's password:
johnsoni@bic.cbio.private's password:

jy01.cbio.private
johnsoni@jy01.cbio.private's password:
johnsoni@jy01.cbio.private's password:
johnsoni@jy01.cbio.private's password:

saba2.cbio.private
The authenticity of host 'saba2.cbio.private (10.0.200.42)' can't be established.
RSA key fingerprint is 89:ba:d9:24:f2:41:27:1d:b4:0e:bb:41:a0:ca:61:1d.
Are you sure you want to continue connecting (yes/no)? no

pitchfork.cbio.private
The authenticity of host 'pitchfork.cbio.private (10.0.201.172)' can't be established.
RSA key fingerprint is bf:2d:98:da:9e:de:6b:ca:d4:37:06:20:64:df:b7:eb.
Are you sure you want to continue connecting (yes/no)? no

u22.cbio.private
johnsoni@u22.cbio.private's password:
t01.cbio.private

The authenticity of host 't01.cbio.private (10.0.200.94)' can't be established.
RSA key fingerprint is d3:92:73:95:b1:34:d6:62:3c:23:f7:68:4b:38:71:69.
Are you sure you want to continue connecting (yes/no)? yes

hpc7328x.cbio.private
The authenticity of host 'hpc7328x.cbio.private (10.0.200.1)' can't be established.
RSA key fingerprint is a9:40:09:1f:b3:e7:5e:76:2d:30:fe:88:d9:fa:d1:73.
Are you sure you want to continue connecting (yes/no)? no

ray.cbio.private
The authenticity of host 'ray.cbio.private (10.0.200.174)' can't be established.
RSA key fingerprint is 0d:5a:4c:32:3c:35:27:9d:f7:df:0f:1a:64:e1:93:4d.
Are you sure you want to continue connecting (yes/no)? no

sol.cbio.private
The authenticity of host 'sol.cbio.private (10.0.200.67)' can't be established.
RSA key fingerprint is c8:f5:6f:c3:c2:d2:31:e8:8d:54:37:6e:b9:4e:3c:27.
Are you sure you want to continue connecting (yes/no)? no

saba3.cbio.private
The authenticity of host 'saba3.cbio.private (10.0.200.60)' can't be established.
RSA key fingerprint is 2f:c2:d4:12:cc:06:4f:b8:25:21:71:a0:49:d7:4f:eb.
Are you sure you want to continue connecting (yes/no)? no

primo.cbio.private
The authenticity of host 'primo.cbio.private (10.0.201.198)' can't be established.
RSA key fingerprint is 9f:d7:b8:f0:5e:2a:84:cf:51:67:1f:da:9c:1f:89:85.
Are you sure you want to continue connecting (yes/no)? no

alpha.cbio.private
The authenticity of host 'alpha.cbio.private (10.0.200.46)' can't be established.
RSA key fingerprint is ef:ec:90:cf:98:3a:14:be:cb:0c:15:42:c6:5a:86:71.
Are you sure you want to continue connecting (yes/no)? no

delphi.cbio.private
The authenticity of host 'delphi.cbio.private (10.0.201.171)' can't be established.
RSA key fingerprint is ce:ca:8e:33:ae:ff:36:a5:18:6c:40:e0:68:c5:d6:a5.
Are you sure you want to continue connecting (yes/no)? no

rhea.cbio.private
The authenticity of host 'rhea.cbio.private (10.0.200.45)' can't be established.
RSA key fingerprint is 10:5f:81:c0:de:c9:1f:2f:e2:fc:e6:d9:6b:7f:a3:6a.
Are you sure you want to continue connecting (yes/no)? no

u26.cbio.private
johnsoni@u26.cbio.private's password:
johnsoni@u26.cbio.private's password:
johnsoni@u26.cbio.private's password:
helios.cbio.private
The authenticity of host 'helios.cbio.private (10.0.200.69)' can't be established.
RSA key fingerprint is b7:11:cd:1e:d4:5f:12:96:c9:f2:3b:8b:e6:d7:f9:e2.
Are you sure you want to continue connecting (yes/no)? no
```

RSA key doesn't match:
```
jw03.cbio.private
Warning: the RSA host key for 'jw03.cbio.private' differs from the key for the IP address '10.0.200.239'
Offending key for IP in /etc/ssh/ssh_known_hosts:23
Matching host key in /home/johnsoni/.ssh/known_hosts:33
Are you sure you want to continue connecting (yes/no)? yes

jw04.cbio.private
Warning: the RSA host key for 'jw04.cbio.private' differs from the key for the IP address '10.0.200.238'
Offending key for IP in /etc/ssh/ssh_known_hosts:22
Matching host key in /home/johnsoni/.ssh/known_hosts:35
Are you sure you want to continue connecting (yes/no)? no

jw02.cbio.private
Warning: the RSA host key for 'jw02.cbio.private' differs from the key for the IP address '10.0.200.240'
Offending key for IP in /etc/ssh/ssh_known_hosts:24
Matching host key in /home/johnsoni/.ssh/known_hosts:64
Are you sure you want to continue connecting (yes/no)? no
```