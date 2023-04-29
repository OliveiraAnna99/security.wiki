# Introduction 
A criptografia é uma das técnicas utilizadas como forma de proteção dos dados, sendo este um dos principais tópicos discutidos ao longo da disciplina de segurança da informação. Tendo em vista que esse é um de seus fundamentos, o presente documento tem por objetivo registrar os procedimentos utilizados para a obtenção da chave de cada um dos arquivos criptografados por meio da cifra de cesar, bem como entender o que torna um método criptográfico mais fácil ou mais difícil de ser quebrado.


# Cryptografy

O processo de descriptogria, consiste em um conjunto de técnicas de engenharia que permite a reversão de um código criptografado, o arquivo abaixo é apenas um dos três arquivos disponibilizados pelo docente da disciplina. Utilizaremos os arquivos _**caesar.c**_ e _**histrogram.c**_ e para isso utilizarmos o gcc, criando a partir de um arquivo.c um executável que receberá dois parâmetros, sendo eles a chave e o arquivo que queremos aplica-la respectivamente

```bash 

PS C:\Users\annao\college\cryptology> gcc caesar.c -o caesar
PS C:\Users\annao\college\cryptology> ./caesar
Caesar Cipher based encryption and decryption tool.
The result is printed to standard output.

C:\Users\annao\college\cryptology\caesar.exe <key> <file>
  <key>  - Key used to encrypt or decrypt.
  <file> - File to encrypt or decrypt.

```

O primeiro arquivo de nome _3CWp9sI1_ contêm o seguinte conteúdo, que pode ser exibido através do comando **cat**

![image](https://user-images.githubusercontent.com/92751886/235315851-95c15cc1-40db-426f-843f-4d982a22d127.png)

Estudando um pouco mais sobre a natureza de diferentes tipos de arquivos e a estruturação de palavras em diferentes idiomas, coletamos alguns dados uteis para o processo de descriptografia, visto que observamos uma ocorrência que pode nos indicar qual chave foi utilizada nesse arquivo. Damos a esse trecho o nome de hotspot. De maneira resumida, apenas com uma simples ação que consiste em "ler" o documento já encontramos duas possíveis chaves pra esse arquivo. Visto que em nenhuma língua conhecida pelo homem existe a ocorrência de uma letra que se repete sequencialmente mais que 3 vezes, podemos concluir que o _"s"_ indicado na mensagem pode corresponder a um caráter de espaço ou até mesmo nulo, isso porque a base utilizada na codificação possuí 256 símbolos. 

## Table ASCII
|DEC| HEX | CARACTER| |DEC | HEX | CARACTER| |DEC | HEX | CARACTER|
|----|----|-------|--|--|----|-------|--|----|----|--------|
| 32 |20| Space ||98 |62| b ||00 | 00 | NULL |
| 97 |61| a     ||99 |63| c ||101 | 65 | e |
| 115 |73| s     ||100 |64| d||102 | 66 | f |


Supondo que o _s_ no arquivo original corresponda a um caractere de espaço, utilizamos a tabela ascii para verificarmos a distância entre eles, realizando uma simples subtração na qual transformarmos o valor do caractere presente no arquivo criptografado no minuendo da nossa conta e o valor que supomos que ele corresponde, no nosso subtraendo, obtendo assim 115 - 32 = 83 que usaremos como chave. Para utilizarmos o valor obtido como chave devemos nos recordar de que a cifra de cesar consiste em um deslocamento do alfabeto, sendo assim devemos informar esse valor como parâmetro pro nosso algoritmo de criptografia como negativo para que este execute a operação inversa.

![image](https://user-images.githubusercontent.com/92751886/235317326-c70b718e-ab51-49dc-a5ec-34d6caf3ae2e.png)

Salvamos a mensagem obtida dentro do diretório _decrypted_ que se encontra dentro do arquivo _data_ através do seguinte comando: 
![image](https://user-images.githubusercontent.com/92751886/235317532-4764d5ea-620e-431a-b1a9-7f6e2d3651b1.png)

O próximo arquivo a ser descriptografado é o _SgTAPSra_ apresentado na imagem abaixo.



![image](https://user-images.githubusercontent.com/92751886/235318172-b5f201cd-20e3-45c6-8120-4a515a096aee.png)


Utilizaremos no processo de descriptografia desse arquivo o código de _**histograma.c**_ que recebe como parâmetro o valor mínimo de ocorrências que queremos encontrar no arquivo e o arquivo que desejamos analisar. 

```shell script 

PS C:\Users\annao\college\cryptology> gcc histogram.c -o histogram
PS C:\Users\annao\college\cryptology> ./histogram
Prints the amount of occurrencies of each byte on a given file.
The result is printed to standard output.

C:\Users\annao\college\cryptology\histogram.exe <min> <file>
  <min>  - Minimum amount of occurrencies.
  <file> - File to read.

```

As maiores ocorrências encontradas foram as seguintes:
![image](https://user-images.githubusercontent.com/92751886/235318590-5bd38410-dc3c-42cd-93c5-045937451bad.png)

Observamos a discrepância entre o maior número de ocorrências encontradas para o segundo e concluímos por meio do histograma que o caractere mais frequente em questão é o **hex 61** ou **dec 97** e o substituímos por null ou space.


## Frequency of Letters

