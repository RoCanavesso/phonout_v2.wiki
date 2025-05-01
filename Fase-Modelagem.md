# Modelo As Is

## Minimalist Phone

![modelo AS IS drawio](https://github.com/user-attachments/assets/5bf4bb8b-5355-49b5-8370-5806529487f9)
### Problemas:
* Necessário pagar mensalidade;
* Não há recursos de controle parental;
* Não há opção de mostrar relatórios de uso.


## Light Phone

![image](https://github.com/user-attachments/assets/92b71a67-b746-4f33-aa96-684043487618)

### Problemas:
* Necessário adquirir o celular;
* Dificuldade de acesso para compra;
* Preço elevado;
* Não há recursos de controle parental;
* Não há opção de mostrar relatórios de uso.

# Modelo To Be

## Bloqueio de Aplicativos
![image](https://github.com/user-attachments/assets/2946b74a-19c5-4346-b95a-ea98de08e92a)

### Detalhamento das tarefas do processo de Bloquear Aplicativo(s)
| Nome: | Selecionar o botão de bloquear aplicativos |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário clica no botão de bloquear aplicativos afim de bloquear o uso de um aplicativo escolhido |
| Dados de saída: |  |

| Nome: | Identificar aplicativos que podem ser bloqueados |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O Phonout lista todos os aplicativos que ele identificar no celular que são passíveis ao bloqueio |
| Dados de saída: | Lista de aplicativos identificados |

| Nome: | Selecionar o aplicativo a ser bloqueado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O usuário seleciona, da lista de aplicativos identificados, aqueles aplicativos que deseja bloquear seu uso |
| Dados de saída: | Lista de aplicativos escolhidos para serem bloqueados |

| Nome: | Definir o tempo de bloqueio do aplicativo |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem bloqueados |
| Detalhamento: | O usuário define um tempo que desejar para bloquear aqueles aplicativos escolhidos |
| Dados de saída: | Lista de aplicativos escolhidos para serem bloqueados e seu tempo de bloqueio |

| Nome: | Bloquear o aplicativo selecionado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem bloqueados e seu tempo de bloqueio |
| Detalhamento: | Após usuário escolher os aplicativos que deseja bloquear e definir o tempo de bloqueio, o Phonout os bloqueia |
| Dados de saída: | Aplicativos bloqueados conforme configuração do usuário |

## Limitador de Aplicativos
![image](https://github.com/user-attachments/assets/94121a9e-fefb-4099-9ed1-588e8a13435d)

### Detalhamento das tarefas do processo de Limitar Aplicativo(s)
| Nome: | Selecionar o botão de limitar aplicativos |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário clica no botão de limitar aplicativos afim de impor um limite diário de uso desses aplicativos |
| Dados de saída: |  |

| Nome: | Identificar os aplicativos que podem ser limitados |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O Phonout lista todos os aplicativos que ele identificar no celular que são passíveis ao limite |
| Dados de saída: | Lista de aplicativos identificados |

| Nome: | Selecionar o aplicativo a ser limitado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O usuário seleciona, da lista de aplicativos identificados, aqueles aplicativos que deseja limitar seu uso diário |
| Dados de saída: | Lista de aplicativos escolhidos para serem limitados |

| Nome: | Definir um tempo de uso diário do aplicativo |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem limitados |
| Detalhamento: | O usuário define um tempo de uso diário que desejar para limitar os aplicativos escolhidos |
| Dados de saída: | Lista de aplicativos escolhidos para serem limitados e seu tempo de uso diário |

| Nome: | Limitar o aplicativo selecionado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem limitados e seu tempo de uso diário |
| Detalhamento: | Após usuário escolher os aplicativos que deseja limitar e definir o tempo de uso diário, o Phonout os limita |
| Dados de saída: | Aplicativos limitados conforme configuração do usuário |

## Relatórios de Uso
![image](https://github.com/user-attachments/assets/fcc5940d-87da-40eb-b6eb-97178ed47c88)

### Detalhamento das tarefas do processo de Visualizar Relatórios de Uso
| Nome: | Selecionar a opção de visualizar relatórios |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário clica na opção de visualizar relatórios e o direciona a aba de relatórios de uso |
| Dados de saída: | Aba de relatórios de uso |

| Nome: | Identificar os aplicativos que já foram usados |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O Phonout busca a lista de aplicativos identificados para obter os dados de uso de cada aplicativo dessa lista |
| Dados de saída: | Lista de aplicativos identificados e seus dados |

| Nome: | Calcular o tempo de uso dos aplicativos |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados e seus dados |
| Detalhamento: | O Phonout, com os dados de uso de cada aplicativo identificado, calcula o tempo de uso de cada aplicativo para futuras análises |
| Dados de saída: | Cálculos de tempo de uso de cada aplicativo |

| Nome: | Gerar gráficos com dados de tempo de uso |
| ------------- | ------------- |
| Dados de entrada: | Cálculos de tempo de uso de cada aplicativo |
| Detalhamento: | O Phonout, com os cálculos de tempo de uso de cada aplicativo, gera gráficos para melhor visualização desses dados para o usuário, e assim gerando o relatório de uso |
| Dados de saída: | Relatórios de uso com gráficos gerados |

| Nome: | Receber relatórios |
| ------------- | ------------- |
| Dados de entrada: | Relatórios de uso com gráficos gerados |
| Detalhamento: | O Phonout mostra os relatórios criados na aba de relatórios de uso, possibilitando ao usuário visualizar |
| Dados de saída: |  |

## Alertas e Notificações
![image](https://github.com/user-attachments/assets/f5143d78-9976-4f32-9fda-a42efb2921b1)

### Detalhamento das tarefas do processo dos Alertas e Notificações
| Nome: | Exceder o uso de um aplicativo |
| ------------- | ------------- |
| Dados de entrada: | Dados de tempo de uso dos aplicativos |
| Detalhamento: | O usuário recebe uma notificação caso seu tempo de uso diário de certo aplicativo limitado expirar |
| Dados de saída: | Sinal de alerta (boolean) |

| Nome: | Enviar um alerta ao usuário |
| ------------- | ------------- |
| Dados de entrada: | Sinal de alerta (boolean) |
| Detalhamento: | O Phonout recebe um sinal de alerta booleano que manda um comando ao SO do celular, que envia uma notificação ao usuário |
| Dados de saída: | Notificação de tempo uso diário expirado |

| Nome: | Receber notificação |
| ------------- | ------------- |
| Dados de entrada: | Notificalão de tempo de uso diário expirado |
| Detalhamento: | O usuário recebe a notificação do SO, o informando que seu tempo de uso diário de certo aplicativo foi expirado |
| Dados de saída: |  |

## Modo de emergência
![image](https://github.com/user-attachments/assets/a761c698-b18c-43f1-a40b-de3218de8f4a)

### Detalhamento das tarefas do processo do Modo de emergência
| Nome: | Selecionar modo de emergência |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário seleciona o botão de modo de emergência caso sinta a necessidade, enviando um sinal de emergência ao Phonout |
| Dados de saída: | Sinal de emergência (boolean) |

| Nome: | Desbloquear todos os aplicativos limitados |
| ------------- | ------------- |
| Dados de entrada: | Sinal de emergência (boolean) |
| Detalhamento: | O Phontou recebe o sinal de emergência, desbloqueando todos os aplicativos que possuem qualquer tipo de limitação e só os bloqueando novamente caso o modo de emergência seja desligado |
| Dados de saída: | Desbloqueio de todos os aplicativos limitados |

| Nome: | Acessar todos os aplicativos |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário tem acesso a todos os aplicativos do celular, ignorando os limites e bloqueios |
| Dados de saída: |  |

## Controle Parental
![image](https://github.com/user-attachments/assets/4ec45377-55ef-49d1-9f72-d184e03c2a00)

### Detalhamento das tarefas do processo do Controle Parental
| Nome: | Criar uma senha para controle parental |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O admin (pais) do controle parental define uma senha para barrar as configurações do Phonout ao usuário filho |
| Dados de saída: | Senha do controle parental |

| Nome: | Salvar a senha para o controle parental |
| ------------- | ------------- |
| Dados de entrada: | Senha do controle parental |
| Detalhamento: | O Phonout recebe a senha criada pelo admin e salva no celular do usuário |
| Dados de saída: | Senha registrada |

| Nome: | Selecionar aplicativos que deseja bloquear |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O admin seleciona os aplicativos da lista de aplicativos identificados que deseja impor um limite ou bloqueio, configurando conforme desejar |
| Dados de saída: | Lista de aplicativos escolhidos para serem bloqueados |

| Nome: | Bloquear aplicativo desejado com senha de controle parental |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem bloqueados |
| Detalhamento: | O admin bloqueia o uso dos aplicativos desejados, impossibilitando do usuário filho acessar os aplicativos e as configurações do controle parental sem a senha do admin |
| Dados de saída: | Aplicativos bloqueados pelo controle parental |

# Diagrama de Casos de Uso v2
![DiagramaUC_v3](https://github.com/user-attachments/assets/8d744917-a534-47be-ae47-5878e70ff81a)

