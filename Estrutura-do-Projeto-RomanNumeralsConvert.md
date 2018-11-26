# Estrutura

## A estrutura dos projetos está organizada da seguinte forma:

O projeto contempla a conversão de números do sistema romano, para números do sistema decimal. 

## O projeto foi iniciado com a criação dos seguintes testes:
Classe: RomanNumeralsConverterTest.java
* **@BeforeClass testConversionTable** Verifica se a tabela de conversão de dados romanos para decimal é sincera. 
* **@Before createConverter** Prepara a classe converter para cada teste a ser realizado.
* **@Test testNumberI** Verifica se é possível converter o número 1.
* **@Test testNumberV** Verifica se é possível converter o número 5.
* **@Test testNumberX** Verifica se é possível converter o número 10.
* **@Test testNumberWithEqualsCharacters** Verifica se é possível converter um simbolo com 3 caracteres. Ex: III
* **@Test testNumberWithMultiplesSumsToConversion** Verifica se é possível converter um número que necessita de somas para realizar sua conversão. Ex: XXXIII.
* **@Test testNumberI** Verifica se é possível converter o número 1
* **@Test testNumberI** Verifica se é possível converter o número 1
* **@Test testNumberI** Verifica se é possível converter o número 1



## Pacote main contém: 
### Classe: ConverterApplication.java 
            Utilizada para rodar a aplicação e receber os dados de entrada.

## Pacote model contém: 
### Classe: LastNumbers.java
            Esta classe, que contempla o padrão builder, auxilia no armazenamento e transferência dos dados de entrada para validação das regras do sistema de representação romana. 

## Pacote utils contém: 
### Classe: RomanNumeralsConverter.java 
            Esta classe utilitária contempla as regras de negócio do sistema de representação romana.  




