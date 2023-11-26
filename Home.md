# Bem vindo a página do GitHub do projeto de Teoria dos Grafos sobre os locais de São Paulo


# Projeto - Grafo dos locais de São Paulo

## Membros do Grupo

**Enzo Ryo Maeda Kanbayashi - 41928369**

**Gustavo Aragão Guedes - 32089678**

**Gustavo Fernandes Costa - 32161093**
## Link do Replit
https://replit.com/@Emaeda98/Projeto-2-Grafos

## Vídeo do projeto

https://youtu.be/GDbQ1DRFzG4

## Objetivo do projeto

Reduzir a poluição do estado de São Paulo através da otimização de rotas entre os pontos da cidade.

Os dois objetivos contemplados pela ODS são:

• 11 - Cidades e comunidades sustentáveis

• 13 - Ação contra a mudança global do clima

## Lista dos Locais

Foram selecionados:

• Pontos Turísticos

• Estações de Metro

• Shoppings

## Locais do projeto

1) Parque Ibirapuera
2) Catedral da Sé
3) Pinacoteca de São Paulo
4) Beco Do Batman
5) Estádio Morumbi
6) Bairro da Liberdade
7) Avenida Paulista
8) Estádio Allianz Parque
9) Neo Química Arena
10) Mercado Municipal
11) Universidade Presbiteriana Mackenzie
12) MASP
13) Museu do Futebol
14) Teatro Municipal
15) 25 de Março
16) Jardim Botânico
17) Edifício Itália
18) Copan
19) Estação da Sé
20) Estação Pinheiros
21) Estação da Luz
22) Ponte Estaiada
23) Viaduto do Chá
24) Viaduto Santa Ifigênia
25) Praça da República
26) Vale do Anhangabaú
27) Pateo do Colégio
28) Museu Paulista
29) Palácio dos Bandeirantes
30) Aquário de São Paulo
31) Zoológico de São Paulo
32) Monumento dos Bandeirantes
33) Shopping Iguatemi
34) Shopping JK
35) Shopping Morumbi
36) Shopping Ibirapuera
37) Shopping Aricanduva
38) Zoo Safari
39) Shopping Anália Franco
40) Shopping El Dorado
41) Shopping Tatuapé
42) Shopping Tamboré
43) Shopping Cidade de São Paulo
44) Farol Santander
45) Parque Ibirapuera
46) Parque Villa-Lobos
47) Praia Grande
48) Edifício Altino Arantes
49) Teatro Municipal de São Paulo
50) Museu Catavento

## Grafo do projeto

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/80228173/ab9942de-8944-4550-8898-751ea9af48f8)

## Como o arquivo grafo.txt funciona:

A primeira linha é o número de vértices. 

A segunda linha é o número de arestas.

A terceira é a linha que contém as informações da aresta onde o primeiro número é o número do vértice inicial, o segundo o vértice final e o terceiro o peso da aresta ou distância entre as duas vértices.

**Exemplo do grafo.txt:**

50

150

1 2 5

1 3 8

1 4 6

1 5 10

1 6 5

1 7 9

1 8 9

1 9 22

1 10 8

1 11 7

## Interface do Menu do programa
![Capturar](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/ee1ba2fa-626f-471f-bb72-1e48a06ff367)

## Opções

**Entradas inválidas:** O programa rejeita qualquer valor de entrada que não seja os que estão no menu.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/76ef5e1b-2ee4-4330-98ad-dc7e20ffd968)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/9c97f904-9c9f-4bf4-b9e9-da901faf49ac)

**1. Inserir Vértice:** Pede para o usuário digitar um novo vértice para inserir no grafo. Não haverá inserção se o vértice já existir no grafo.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/4d53bd81-ff27-4064-aecb-66eef396a682)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/1b6604d3-8347-4194-bca5-426f5ea37d21)

**2. Inserir aresta:** Pede para o usuário digitar o número dos dois vértices que serão interligados pela nova aresta e pede para digitar o valor (nesse caso em km) dessa nova aresta.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/a1b54bd0-6584-4af1-a644-737b9a0d124d)

**3. Remover vértice:** Pede para o usuário digitar o número do vértice a ser removido, caso ele exista no grafo. O vértice removido não aparecerá no novo grafo gerado.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/51ae9abc-03b1-46ce-83bd-80dce6ea7a10)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/2c9c41cc-29b6-4b20-b9a2-832dcc9b7ca1)

**4. Remover aresta:** Pede para o usuário digitar o número dos dois vértices cuja aresta que os interliga será removida, caso eles existam no grafo. A aresta removida não aparecerá no novo grafo gerado.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/d1522c80-b344-458e-9114-fe0ad86ac72b)

**5. Mostrar grafo:** Fornece ao usuário a impressão da iteração mais recente do grafo.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/9a848ea1-9c64-4aa4-937c-11deb5d548b4)

**6. Mostrar conectividade:** Fornece ao usuário o tipo de conectividade do grafo atual.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/ebeafb9f-7a8f-4328-8db7-cfc4649f4ffc)

**7. Mostrar conteúdo do arquivo:** Fornece ao usuário o conteúdo do arquivo do grafo atual em uma outra topologia.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/1aaa676b-b085-4f02-8ba5-0cdd72d52626)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/7cfddabe-c177-4439-bb04-7531f1b306dc)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/c805f360-b885-4dc8-91d9-82a44b537424)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/1c0c602e-face-46e2-a962-1c9a6d4c1dbe)

**8. Salvar no arquivo grafo2.txt:** Salva a iteração atual do grafo em um arquivo .txt separado.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/d6e3fa5e-a627-4914-ab2c-c09677f2e68f)

**9. Caminhos Mínimos:** Mostra a distância do local inicial que o usuário digita até todos os outros locais do grafo.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/5bc5b31c-d4fe-41a2-91b5-eb7f81320d0e)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/a37a3655-5705-445c-b687-eaf29ff94177)

**10. Ver em que grupo cada local esta (Coloracao):** Mostra a qual é a coloração de cada um dos vértices do grafo.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/4869d1fd-40ac-43f8-a7a2-2fefbfd2a52f)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/efc4b72b-4db4-45f2-85ff-a5236f18c7d1)

**11. Ver quantos locais estao ligados diretamente ao local selecionado:** Mostra o grau do local digitado pelo usuário.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/53833a03-b8c0-4f56-96ae-ae4146cdecba)

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/a28d0fcb-77aa-46c0-a484-fa1d1e5fe3a8)

**12. Verificar se o grafo e euleriano:** Mostra se o grafo é euleriano ou não.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/44169996-c065-4b59-a028-bf32f562b2f7)

**13. Sair:** Encerra o programa e libera o espaço que ele ocupou.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/d094b327-2731-43ac-a48f-86642b40b05b)

## Códigos

**Pasta “Matriz”:**

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/7208b6d8-caf3-4fff-baba-d0dd2b3247af)

**grafo.txt:** arquivo de texto original do grafo sem alterações.

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/0e6b6ff4-8fd5-41b3-9b0a-d1498cbc5554)

...

**TGrafo.h :**

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/23fa5124-3cf6-44e2-ba45-1744d5d064ac)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/23a35d55-36ba-4f97-b93b-1f6f0c77af91)

**TGrafo.cpp:**

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/50c793ab-3caf-4654-9600-3bd70d81956c)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/5610efd8-e218-452f-8155-ff260fb70024)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/6fa1eb29-7533-4885-bf39-71cecb8d5a60)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/5de57492-16db-4d8e-99fa-74d947221c1f)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/8112bf6c-041a-42f3-a897-1b02e90d79aa)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/5278d649-cca6-4792-96ba-f031d381f211)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/c1734787-eb23-443a-a156-efde2f3a621e)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/c9060dbe-3cc8-4101-9bdf-42f7f86804c4)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/0414a8b5-fd48-44be-b185-cea61b10adb5)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/34540124-bd89-4185-acf0-caf3f4796316)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/ed4e08ac-d7b5-429e-8ae6-83bfad87e1d2)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/44fe11d3-035b-472e-a813-05398a51eb27)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/31558bc5-f498-42ec-a6f4-54e3236db805)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/06ca0c42-6bbe-44ef-9c33-5a3598592b2a)

**mainTeste.cpp:**

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/b90d5aa8-1fe5-4706-b752-d75db53ff4de)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/222208bf-090d-42db-b787-f9df0c979a8f)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/58786fbc-059a-4cd0-b94f-ed1c803356fd)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/50706e35-e7cb-4d5b-a17e-de0d85f1125e)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/a5af0b7e-edc3-452d-bd04-e73c68cd6b60)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/3bb07daa-9fe6-4475-b11a-fb9d478cdbc6)
![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/f99c277e-e4d6-44af-8fe1-c4cfb58d8126)

**grafo2.txt:** Arquivo de texto da iteração mais recente do grafo (modificada).

![image](https://github.com/enzomaeda1/Projeto-de-Teoria-de-Grafos/assets/64610385/d014391c-55b4-4646-ae0f-060308d9dc77)

...










