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
for node in u36.cbio.private x31.cbio.private u09.cbio.private u01.cbio.private f02.cbio.private u32.cbio.private jx10.cbio.private s01.cbio.private w01.cbio.private x29.cbio.private x22.cbio.private s07.cbio.private s17.cbio.private x28.cbio.private x23.cbio.private u21.cbio.private u19.cbio.private s20.cbio.private x34.cbio.private u31.cbio.private u35.cbio.private s06.cbio.private jx12.cbio.private u13.cbio.private x24.cbio.private u24.cbio.private s14.cbio.private u15.cbio.private juno.cbio.private u27.cbio.private u17.cbio.private u25.cbio.private s12.cbio.private x27.cbio.private u18.cbio.private jx18.cbio.private u16.cbio.private s05.cbio.private u34.cbio.private jx14.cbio.private s16.cbio.private u23.cbio.private e06.cbio.private x32.cbio.private s18.cbio.private u28.cbio.private s09.cbio.private x21.cbio.private u07.cbio.private w01-head.cbio.private jx16.cbio.private u29.cbio.private e02.cbio.private u20.cbio.private u12.cbio.private s08.cbio.private s04.cbio.private f01.cbio.private t02.cbio.private s13.cbio.private u03.cbio.private s19.cbio.private x30.cbio.private jx13.cbio.private jx20.cbio.private s11.cbio.private s03.cbio.private u11.cbio.private u02.cbio.private u05.cbio.private jx01.cbio.private s15.cbio.private s21.cbio.private selene.cbio.private jx15.cbio.private jx17.cbio.private x26.cbio.private u06.cbio.private s10.cbio.private x25.cbio.private s02.cbio.private u04.cbio.private x33.cbio.private u08.cbio.private u30.cbio.private u10.cbio.private ja05.cbio.private ja02.cbio.private ja03.cbio.private ja10.cbio.private ja07.cbio.private ja04.cbio.private ja08.cbio.private ju14.cbio.private; do echo $node;
	ssh $node find /scratch -user accessbot 2>1 | grep -v denied; \
done
```

#### More concise:
```
for node in `arp -a | cut -d' ' -f 1 | grep cbio.private`; do \
    echo $node;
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
