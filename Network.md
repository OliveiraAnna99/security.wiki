# Introduction



# Ports


```shell
ss -tulpn
```

O presente código verifica se as portas dentro do espaço delimitado pelo for estão abertas

```python
import sys
import socket

if __name__ == "__main__":
	for i in range(13, 101):
		s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
		s.settimeout(1)
		try:
		  s.connect((sys.argv[1], i))
		  print("open", i)
		except Exception as e:
		  print("error", i, e)
```