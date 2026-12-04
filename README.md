# 💇 Bot de Agenda para Cabeleireira (n8n + Telegram)

Bot de Telegram que registra e consulta agendamentos de uma cabeleireira, usando **n8n (Community Edition, gratuito, self-hosted)** e **Google Sheets** como banco de dados.

Projeto de portfólio pessoal.

## Funcionalidades 

- `/agendar` registra um atendimento na planilha (cliente, data, horário, serviço, valor, duração) *(Fase 1)*
- `/agenda` lista os atendimentos de um dia, com total de atendimentos e valor *(Fase 1)*
- Checagem de **conflito de horário** (considera a duração de cada atendimento) *(Fase 1)*
- Validação de data, horário, valor e duração, com mensagens de erro claras *(Fase 1)*
- Restrição de acesso por `chat_id` *(Fase 1)*
- **Lembrete diário às 19h** com os atendimentos do dia seguinte *(Fase 2)* 
- `/cancelar` cancela um atendimento (ele deixa de aparecer na agenda e no lembrete) *(Fase 3)*
- `/remarcar` muda a data e o horário de um atendimento, com checagem de conflito *(Fase 3)*
- `/concluir` fecha o dia: marca como concluídos os atendimentos pendentes e mostra o resumo *(Fase 4)*
- `/faltou` registra falta de um ou mais atendimentos *(Fase 4)*
- `/relatorio` mostra o resumo do mês: atendimentos concluídos, horas, valor recebido, faltas, cancelados e totais por serviço *(Fase 5)*

## Comandos

| Comando | Exemplo |
|---|---|
| `/agendar cliente; data; horário; serviço; valor; duração (opcional)` | `/agendar Maria; 05/12; 14:00; escova; 80; 45` |
| `/agenda [data]` | `/agenda 05/12`, `/agenda hoje`, `/agenda amanha` |
| `/meuid` | mostra o seu `chat_id` |
| `/ajuda` | lista os comandos |
| `/remarcar id; nova data; novo horário` | `/remarcar 7; 05/12; 15:00` |
| `/cancelar id` | `/cancelar 7` |
| `/concluir [data]` | `/concluir 03/12` (sem data, vale hoje) |
| `/faltou id` | `/faltou 7` ou `/faltou 7 9 12` |
| `/relatorio [mm/aaaa]` | `/relatorio 11/2026` (sem data, vale o mês atual) |

![Comandos do bot no Telegram](docs/imgComandos_telegram_bot.png)

Detalhes:
- A duração é em minutos. Se omitida, o padrão é 60.
- Data aceita `dd/mm` ou `dd/mm/aaaa`. Sem ano, usa o ano atual (ou o próximo, se a data já passou).
- Valor aceita `80`, `80,50` ou `R$ 80`.
- O `id` aparece na `/agenda`, depois do `#`. Também funciona `/cancelar #7`.
- `/remarcar` mantém cliente, serviço, valor e duração. Só muda data e horário.
- Atendimentos cancelados não podem ser remarcados: faça um novo `/agendar`.
- `/concluir` só aceita hoje ou dias que já passaram.
- `/faltou` pode ser usado antes ou depois do `/concluir`: se o atendimento já estava concluído, ele passa a ser falta.
- Atendimentos concluídos ou com falta não podem ser cancelados nem remarcados. Para outro horário, faça um novo `/agendar`.
- Quem faltou deixa o horário livre para novos agendamentos.
- `/relatorio anterior` mostra o mês passado, e `/relatorio 11` usa o ano atual.

## Fluxo do workflow

```
Telegram Trigger → Parse comando → Precisa da planilha?
                                     ├─ sim → Ler planilha → Processar → Gravar?
                                     │                                    ├─ sim → Gravar agendamento → Confirmar → Responder
                                     │                                    └─ não → Atualizar?
                                     │                                               ├─ sim → Atualizar planilha → Confirmar → Responder
                                     │                                               └─ não → Responder
                                     └─ não → Responder
```
![Fluxo do bot no n8n](docs/img2_fluxo_n8n.png)

- **Parse comando** (Code): interpreta e valida a mensagem.
- **Processar** (Code): checa conflito e gera o `id`, ou monta a agenda do dia.
- **Responder** (Telegram): um único nó de resposta para todos os caminhos.
- **Atualizar?** (If): decide se a planilha precisa ser alterada (cancelar, remarcar, concluir ou registrar falta).
- **Atualizar planilha** (Google Sheets): altera `status`, `data` e `horario` da linha do atendimento, uma vez por atendimento.

## Lembrete diário (Fase 2)

Um segundo workflow (`workflows/lembrete-diario.json`) envia todo dia, às **19:00**, a agenda do dia seguinte para a cabeleireira.

```
Todo dia às 19h ─┐
                 ├→ Ler agenda → Montar lembrete → Enviar lembrete
Testar agora ────┘
```
![Fluxo workflow Lembrete Diario](docs/img3_fluxo_telegram_bot.png)
Exemplo de mensagem:

```
🔔 Agenda de amanhã (quinta-feira, 03/12/2026)

10:00 - Carol | Progressiva | 2h | R$ 200,00
14:00 - Kiara | Pintar | 1h18 | R$ 100,00

Total: 2 atendimento(s) | 3h18 | R$ 300,00
```
![Lembrete diário no Telegram](docs/imgLembreteDiario_telegram_bot.png)

- Lê a mesma planilha em que o bot grava e ordena por horário.
- Ignora atendimentos com status `cancelado`.
- Quando não há atendimentos, avisa "nenhum agendamento" (configurável em `AVISAR_SE_VAZIO`).
- O destinatário é definido em `CHAT_ID_DESTINO`, no nó *Montar lembrete*.
- O botão **Testar agora** permite receber a mensagem na hora, sem esperar as 19h.

**Configuração:** importe o JSON em um workflow novo, escolha as credenciais (Google Sheets e Telegram), a planilha e a aba `Agendamentos`, ajuste `CHAT_ID_DESTINO` e clique em **Publish**.

> O n8n precisa estar rodando às 19h. Se estiver desligado nesse horário, o lembrete daquele dia não é enviado.

## Relatório mensal (Fase 5)

O comando `/relatorio` resume os atendimentos de um mês. Pode ser pedido a qualquer momento: no meio do mês, ele mostra o que já aconteceu e o que ainda está previsto.

```
/relatorio              → mês atual
/relatorio 11/2026      → um mês específico
/relatorio anterior     → mês passado
```

![Relatório mensal no Telegram](docs/imgRelatorio_telegram_bot.png)

### O que o relatório mostra

| Item | Como é calculado |
|---|---|
| ✅ Concluídos | atendimentos com status `concluido`, com horas trabalhadas e valor recebido |
| ❌ Faltas | atendimentos `faltou`, com a porcentagem e o valor não recebido |
| 🗑️ Cancelados | quantidade de atendimentos `cancelado` |
| ⏳ A realizar | atendimentos de hoje em diante, com o valor previsto |
| ⚠️ Sem fechamento | dias que já passaram e ainda estão como `agendado` (falta usar `/concluir`) |
| Ticket médio | valor recebido dividido pelos concluídos |
| Por serviço | quantidade e valor por serviço, entre os concluídos (os 10 maiores) |

O valor recebido e as horas dependem do uso do `/concluir` e do `/faltou` ao fim de cada dia. Quando algum dia passado fica sem fechamento, o relatório avisa em "Sem fechamento".

### Casos tratados

- Mês sem registros: `📊 11/2026: nenhum atendimento registrado.`
- Mês inválido: `Mês inválido: "15". Use de 1 a 12.`

## Planilha

![Planilha de agendamentos](docs/img1_planilha_bot.png)

Crie uma planilha no Google Sheets com uma aba chamada **`Agendamentos`** e estes cabeçalhos na linha 1, nesta ordem:

```
id | cliente | data | horario | servico | valor | duracao_min | status | criado_em
```

Dica: formate as colunas `data` e `horario` como **Texto simples** (Formatar → Número → Texto simples) para o Google não converter os valores.

Valores da coluna `status`:

| Status | Significado | Aparece na agenda? |
|---|---|---|
| `agendado` | marcado, ainda vai acontecer | sim |
| `concluido` | atendimento realizado | sim, com ✅ |
| `faltou` | cliente não compareceu | sim, com ❌ |
| `cancelado` | desmarcado | não |

Atendimentos cancelados são ignorados na agenda, na checagem de conflito e no lembrete.

## Como rodar no Windows (PowerShell + ngrok)

O Telegram precisa alcançar o n8n por uma URL pública https, então o ngrok expõe o n8n local.

**Terminal 1** (ngrok):

```powershell
ngrok http 5678
```

Copie a URL `https://xxxx.ngrok-free.app` que aparece. Na conta gratuita você também pode reservar um domínio fixo no painel do ngrok e usar `ngrok http --url=SEU-DOMINIO.ngrok-free.app 5678`, assim a URL não muda a cada reinício.

**Terminal 2** (n8n):

```powershell
$env:N8N_WEBHOOK_URL = "https://xxxx.ngrok-free.app/"
$env:GENERIC_TIMEZONE = "America/Sao_Paulo"
n8n start
```

Abra o n8n em `http://localhost:5678`.

> Se a URL do ngrok mudar, reinicie o n8n com a nova `N8N_WEBHOOK_URL` e publique o workflow de novo (Unpublish/Publish) para o Telegram registrar o webhook outra vez.

## Configuração

1. **Bot:** no Telegram, fale com o `@BotFather`, use `/newbot` e guarde o token.
2. **Importar:** no n8n, crie um workflow vazio e use o menu `⋯` → *Import from file* → `workflows/bot-agendacabeleireira.json`. O lembrete (`workflows/lembrete-diario.json`) é importado do mesmo jeito, em outro workflow.
3. **Credenciais:**
   - Telegram API (token do BotFather) nos nós *Telegram Trigger* e *Responder*.
   - Google Sheets OAuth2 nos nós *Ler planilha* e *Gravar agendamento*. Copie a **OAuth Redirect URL** mostrada na credencial (com o ngrok, algo como `https://xxxx.ngrok-free.dev/rest/oauth2-credential/callback`) para *URIs de redirecionamento autorizados* no Google Cloud, e adicione seu e-mail em *Usuários de teste*.
   - Google Sheets OAuth2 nos nós *Ler planilha*, *Gravar agendamento* e *Atualizar planilha*. (resto igual)
4. **Planilha:** nos nós do Google Sheets, selecione a sua planilha e a aba `Agendamentos`.
5. **Segurança:** envie `/meuid` ao bot e coloque o número em `ALLOWED_CHAT_IDS` no nó *Parse comando*, por exemplo `[123456789, 987654321]`.
6. **Publicar** o workflow (botão *Publish*) e testar.

## Testes rápidos

 Comando | Resultado esperado 
```
/agendar Mariana; 02/12/2026; 14:30; Escova; 180; |  → ok
/agendar Letycia; 02/12/2026; 10:30; Escova; 180; |  → ok
/agendar Ana; 02/12/2026; 16:45; corte; 80    | →ok
/agendar Carol; 03/12/2026; 10:00; Progressiva; 200; 120;  | → ok
/agendar Kiara; 03/12/2026; 14:00; Pintar; 100; 1,3h;  | → ok
/agendar Joana; 04/12; 10:00; Corte; 50  | → ok
/agendar Claudia; 02/12/2026; 11:00; Corte; 80   | → avisar conflito
/agendar Laysa; 32/12/2026; 14:00; Escova; 180;  | → data inválida
/agenda 02/12/2026   | → consulta
/cancelar 7   | → cancela
/remarcar 4; 04/12; 08:00   | → remarca e confirma
/cancelar 7   | → "já está cancelado"
/remarcar 30; 06/12; 11:00   | → "Não encontrei o atendimento #30"
/concluir 01/12   | → fecha os agendados do dia com resumo
/faltou 10   | → "❌ Falta registrada"
/agenda 01/12/2026   | → ✅ nos concluídos e ❌ na falta
/concluir 01/12    | → "já estão concluídos"
/concluir 03/12    | → "o dia ainda não chegou"
/relatorio    | → relatório do mês atual (com dados)
/relatorio anterior    | → "nenhum atendimento registrado" (mês vazio)
/relatorio 15/2026     | → "Mês inválido"
```
<details>
<summary>📸 Ver prints dos testes</summary>

### Agendar e consultar agenda
![Agendar](docs/img1_telegram_bot.png)
![Agendar](docs/img2_telegram_bot.png)
![Consultar](docs/img3_telegram_bot.png)

### Cancelar e remarcar
![Cancelar](docs/imgCancelar_telegram_bot.png)
![](docs/img7_telegram_bot.png)
![Remarcar](docs/imgRemarcar_telegram_bot.png)


### Concluir e registrar falta
![Concluir](docs/imgConcluir_telegram_bot.png)
![Concluir](docs/img10_telegram_bot.png)

![Faltou](docs/imgFaltar_telegram_bot.png)

</details>

## Roadmap

- [x] **Fase 1:** agendar e consultar
- [x] **Fase 2:** lembrete automático dos atendimentos do dia seguinte (Schedule Trigger)
- [x] **Fase 3:** cancelar e remarcar
- [x] **Fase 4:** `/concluir` (fecha o dia) e `/faltou` (registra falta)
- [x] **Fase 5:** `/relatorio mm/aaaa` com atendimentos, horas trabalhadas, serviços e valores

## Limitações

- O bot e o lembrete só funcionam com o n8n rodando: se o computador estiver desligado, suspenso ou sem internet às 19h, o lembrete daquele dia não é enviado.
- Para uso contínuo, o ideal é hospedar o n8n em um servidor (Render, Railway ou uma VPS).

## Stack

n8n (Community) · Telegram Bot API · Google Sheets · JavaScript (nó Code) · ngrok

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.