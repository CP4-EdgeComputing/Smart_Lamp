## Smart Lamp - IoT com ESP32, MQTT e FIWARE

## DESCRIÇÃO

O projeto Smart Lamp consiste no desenvolvimento de uma lâmpada inteligente integrada a um ecossistema de Internet das Coisas (IoT), utilizando o microcontrolador ESP32 e comunicação via protocolo MQTT.

A solução permite o controle remoto da lâmpada, o monitoramento da luminosidade ambiente e o envio de dados em tempo real. O projeto segue o conceito de entidades da plataforma FIWARE, promovendo interoperabilidade e integração com sistemas inteligentes.

## ARQUITETURA

![alt text](<Arquiterura_do_Projeto/SmartLamp.png>)

## MODELO DE ENTIDADE (FIWARE)

A entidade Smart Lamp é modelada como um objeto de dados com atributos e metadados que descrevem seu comportamento dentro de um ambiente IoT.

- Atributos de Estado
    *   Ligado/Desligado
    *   Controle de brilho
    *   Possibilidade de controle de cor

- Atributos de Sensoriamento
    *   Luminosidade ambiente (LDR)
    *   Possibilidade de expansão para outros sensores

- Comandos
    *   Ligar a lâmpada
    *   Desligar a lâmpada
    *   Ajustar configurações via MQTT

- Metadados
    *   Identificador da entidade
    *   Tipo da entidade
    *   Protocolo de comunicação

## FUNCIONALIDADES
*   Controle remoto via MQTT para ligar e desligar a lâmpada
*   Leitura de luminosidade utilizando sensor LDR
*   Publicação dos dados de luminosidade em tópicos MQTT
*   Atualização do estado da lâmpada em tempo real

## SIMULAÇÃO

O projeto pode ser testado online por meio da plataforma Wokwi:

https://wokwi.com/projects/459754104858522625

## EXECUÇÃO

 * 1- Acessar o link da simulação no Wokwi
 * 2-Iniciar a execução do projeto
 * 3-Observar os valores de luminosidade capturados pelo sensor LDR
 * 4-Enviar comandos MQTT para controle da lâmpada
 * 5-Verificar o retorno do estado em tempo real

## EQUIPE

| Nome                           | RM     | Função |
| ------------------------------ | ------ | ------ |
| Fábio Henrique Cabrini         | —      | Autor  |
| Bruno Santos Castilho          | 566799 | Aluno  |
| Maria Luiza Kochonoff da Mata  | 568459 | Aluna  |
| Murilo Jeronimo Ferreira Nunes | 560641 | Aluno  |
| Vinicius Kozonoe Guaglini      | 567264 | Aluno  |


O projeto demonstra a aplicação prática de conceitos de Internet das Coisas utilizando hardware acessível e protocolos amplamente utilizados no mercado. A utilização do FIWARE como base para modelagem de entidades contribui para a construção de soluções escaláveis e interoperáveis.