# Descrição do Arquivo JSON

O arquivo foi retirado do site IMDb, site este feito para avaliações e catálogos de filmes em banco de dados. O retirado contém 15 atributos, porém foram utilizados apenas 5 atributos, sendo eles: title, year, director, rating e idImdb. Transcritos como: Nome, Ano, Diretor, Avaliacao e Id, respectivamente. 
<br><br>


# Desenvolvimento do Aplicativo

Para o desenvolvimento do projeto seguimos os seguintes passos:

## Passo 1: Alocação do arquivo JSON no projeto
O arquivo JSON é colocado na pasta Assets do arquivo Flutter, importando, no arquivo Main, a biblioteca "Dart Convert" para a correta conversão do JSON.
<br><br>
![{3B226AAB-72C8-4D80-8EE5-B4C582B4A280}](https://github.com/user-attachments/assets/4b99b2ef-be9b-462e-8781-f692f25f20ad)


## Passo 2: Construção da classe "Filme"
Identificamos quais seriam os atributos que utilizaríamos para a exibição, assim, foi criada a classe "Filme". Inicializamos os atributos e mapeamos a classe com base no arquivo JSON.
<br><br>

![{50A8E67B-6B60-4987-80E2-ABB3A347027D}](https://github.com/user-attachments/assets/32c9a3d4-9ee4-451f-a8ed-c8716a15bd8a)
 

## Passo 3: Configuração do Main
Inicializamos a classe MainApp para a construção do aplicativo.  Então criamos uma lista vazia para depois armazenarmos os dados mapeados do arquivo JSON. Desenvolvemos uma função de leitura do JSON para permitir a inserção dos valores à lista.
<br><br>

![{26E37D41-09E5-49F5-B6C5-BDD8729CBEAB}](https://github.com/user-attachments/assets/8ac4f818-2d9e-4e37-a349-8bf74c1114fb)

## Passo 4: Estilização 
Utilizamos uma organização em coluna única e centralizada com Cards que apresentam os valores da lista.
<br><br>

![{E98EBCEA-9B70-4877-8233-4CD6CBB24131}](https://github.com/user-attachments/assets/53f2d85f-beae-4760-902f-2a08bc3167e8)






