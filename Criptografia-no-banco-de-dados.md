O MySQL possui um mecanismo nativo de criptografia que, por meio de algoritmos específicos permite criptografar (e descriptografar, dependendo da função adotada) os dados das tabelas.

## AES

O algoritmo AES implementa um modelo simétrico de criptografia. Esse modelo define algoritmos que usam uma mesma chave (um valor pré-estabelecido de no máximo 128 bits) tanto para criptografar quanto para descriptografar os dados. Em outras palavras, a chave funciona como um contrato entre as partes que precisam trocar dados de forma segura, e só quem tiver tal chave poderá entender que dados estão sendo trafegados.

No MySQL, a criptografia com AES pode ser aplicada por meio da função AES_ENCRYPT, enquanto para o processo inverso temos a função AES_DECRYPT. Ambas recebem dois parâmetros: o texto a ser criptografado ou descriptografado, e a chave.

**AES_ENCRYPT(valor, chave)**

Exemplo: `INSERT INTO usuario(login, senha) VALUES('admin', AES_ENCRYPT('12345', 'king');`

**AES_DECRYPT(valor, chave)**

Exemplo: `SELECT nome FROM usuario WHERE login = 'admin' AND AES_DECRYPT(senha, 'king') = '12345';`

É importante que o campo que será criptografado seja definido como sendo do tipo **_VARBINARY_**

Exemplo:
`  CREATE TABLE usuario(id INT AUTO_INCREMENT PRIMARY KEY, nome VARCHAR(30), login VARCHAR(10), senha VARBINARY(255));`