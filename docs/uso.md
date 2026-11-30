# Guia de uso — CACON

Este documento é para os operadores do sistema. Público: enfermeiro de triagem, farmacêutica e equipe da farmácia, profissional do agendamento, técnicos de enfermagem.

---

## As cinco telas do dia a dia

O menu tem só o que se usa todo dia:

| Botão | Endereço | Quem usa | Para quê |
|---|---|---|---|
| **Hoje** | `/` | Enfermeiro de triagem | Escolher a poltrona de quem vem hoje, cadastrar walk-in, ajustar horário |
| **Salão** | `/painel` | Técnicos e enfermeiros do salão | Registrar as etapas de cada paciente |
| **Farmácia** | `/farmacia` | Farmácia | Ver quem foi puncionado, marcar o preparo do QT e avisar que está pronto |
| **Agenda** | `/lista` | Triagem / agendamento | Ver os próximos dias, marcar horário, confirmar presença, agendar quem está esperando |
| **Relatório** | `/relatorio` | Farmacêutica / coordenação | Previsto × real, no fim do expediente |

À direita ficam **⚙ Configuração** (pacientes, escala, parâmetros e auditoria; usada na implantação e quando algo muda) e **Sair**.

**Quem decide é a equipe.** O sistema não sugere, não limita horário e não tem teto de pacientes por dia. Ele guarda o que foi marcado e mede quanto tempo cada atendimento levou de verdade. **Data e horário** se marcam na **Agenda**; **a poltrona** se dá **no dia**, em **Hoje**.

---

## Login

O Salão (`/painel`) e a Farmácia (`/farmacia`) **não exigem login** — decisão deliberada para não criar atrito no tablet ou computador fixo do setor. Por isso, qualquer aparelho da rede do hospital que abrir esses endereços vê os nomes dos pacientes do dia. As outras telas pedem a senha definida em `config.py` (`SENHA_TRIAGEM`).

---

## Agenda — os próximos dias

Um bloco por dia (7, 14 ou 30 dias), com os pacientes em ordem de horário.

- **Horário:** é o primeiro campo da linha. Mude o horário e aparece o botão **Salvar**. Quem ainda não tem horário fica com o campo em amarelo, e o cabeçalho do dia avisa quantos são
- **Por hora:** o cabeçalho de cada dia mostra quantos pacientes começam em cada hora (ex.: "07h: 9"). É só para enxergar o dia e não empilhar todo mundo no mesmo horário: o sistema não limita
- **Confirmação:** depois de ligar para o paciente, clique em **✓ Confirmou** ou **✕ Não confirmou**. O selo fica na linha; **desfazer** volta para pendente. Vale para qualquer dia — o costume é confirmar os de amanhã na tarde anterior
- **Precisam de nova data** (quadro amarelo no topo, só aparece quando há alguém): quem já fez a última sessão e não tem a próxima marcada. A data sugerida segue o intervalo do protocolo; ajuste se precisar, informe o horário e clique em **Agendar**. Não há verificação de vaga
- **+ Agendar paciente novo:** leva a Configuração → Pacientes, para cadastrar alguém que vem num dia futuro (quem chega hoje é walk-in, em Hoje)
- **Baixar planilha** exporta a lista para ligar e confirmar

O horário é o que foi marcado. Se o paciente precisa chegar antes por causa da recepção, isso é combinado por quem liga.

---

## Hoje — o dia de hoje

1. **Aguardando poltrona** (quadro amarelo, só aparece quando há alguém): pacientes de hoje que ainda não têm poltrona. Confira o horário, escolha a poltrona e clique em **Salvar**
2. **Pacientes do dia:** quem já tem poltrona, em ordem de horário, com a **situação** e o horário em que deve terminar. Para mudar horário ou poltrona, clique em **Alterar**; na mesma janela há **Tirar da lista de hoje** para quem não veio
3. Se dois pacientes ficarem na mesma poltrona em horários que se cruzam, aparece **⚠ mesma poltrona que…**. É só um aviso: o sistema não impede
4. **Poltronas agora** mostra cada poltrona com o paciente e a situação — ajuda a escolher uma poltrona livre

**Situação** (as mesmas palavras aparecem no Salão): Aguardando punção → Puncionado → Em QT → Limpar poltrona → Concluído. A punção já inclui a pré-QT: o técnico faz as duas numa ação só.

O paciente só aparece no Salão depois de ter horário **e** poltrona.

#### Cadastrar um walk-in

Clique em **+ Walk-in**. Nome e protocolo são obrigatórios; horário, poltrona, prontuário e telefone ficam à vista; o resto está em **Mais dados (opcional)**:

| Campo | Obrigatório | Notas |
|---|---|---|
| Nome do paciente | Sim | |
| Protocolo | Sim | Escolha da lista ou "Outro protocolo..." para protocolo fora da lista. Os tempos de punção (até a QT) e de QT viram o **previsto** do relatório |
| Horário e poltrona | Não | Se ficarem vazios, o paciente vai para **Aguardando poltrona** |
| Total de ciclos | Recomendado | Usado para saber quando o tratamento termina |
| Ciclos já feitos | Se já estava em tratamento | Só vale para paciente novo no sistema; sem ele a contagem começa do zero. Para quem já tem cadastro, corrija em Configuração → Pacientes → Editar |
| Número de prontuário | Recomendado | |
| Telefone | Recomendado | |
| Nome da mãe + data de nascimento | Recomendado | Dois identificadores para segurança da identificação |
| Convênio / Ordem médica | Se aplicável | Só registro — não muda horário nem poltrona |

O walk-in entra no dia de hoje.

**Protocolo fora da lista:** escolha "Outro protocolo (digitar)", informe o nome e a duração aproximada; em **Mais dados** ajuste **Punção até a QT** e os minutos de QT. Esses valores dão o tempo previsto.

**Punção até a QT** é o tempo entre puncionar e começar a QT, e depende da pré-medicação: sem pré-QT 10 min · pré-QT curta 25 min · padrão 45 min · longa, com hidratação, 100 min. O sistema já sugere pelo protocolo.

---

## Salão — registrar as etapas

1. Botão **Salão** (`/painel`), em qualquer navegador da rede local — não pede senha. Todas as poltronas cabem na tela
2. Cada poltrona mostra o número, o primeiro nome e a situação (ou "chega 07:45" para quem ainda não foi puncionado). A barra embaixo é o tempo já passado em relação ao previsto. O selo verde **QT pronto** aparece quando a farmácia avisou que o QT daquele paciente está pronto
3. **Toque na poltrona** e use o botão grande para registrar a próxima etapa: **Punção** (já com a pré-QT) → **QT** → **Retirada** → **Higienização**. O horário é registrado na hora. A punção é o aviso para a farmácia começar a preparar o QT
4. A QT pode ser registrada mesmo sem o selo QT pronto: o selo é só um aviso
5. Errou o toque? Na mesma janela, clique em **desfazer** ao lado da etapa
6. **Intercorrência:** escreva no campo da janela e clique em **Salvar anotação**. Aparece no Relatório
7. **Agendar a próxima sessão:** depois da retirada, a janela mostra data (já sugerida) e horário. Quem não for agendado aqui aparece em **Precisam de nova data**, na Agenda

A tela se atualiza sozinha a cada 30 segundos (menos quando a janela de uma poltrona está aberta).

---

## Retaguarda — medicação subcutânea (SC)

Quem recebe medicação **subcutânea** não senta numa poltrona, mas ocupa a equipe e a farmácia. A **Retaguarda** registra esses pacientes **sem contar como poltrona ocupada**. Não tem limite de pacientes e não precisa ser criada nos Parâmetros: já vem pronta.

1. **Em Hoje**, no lugar da poltrona, escolha **Retaguarda (SC, sem poltrona)**: em *Aguardando poltrona*, em **Alterar** ou no **+ Walk-in**. Nenhum protocolo vai para a Retaguarda sozinho; quem decide é a triagem
2. **No Salão**, a Retaguarda é a **poltrona R**, depois da última poltrona, com borda tracejada. Ela mostra quantos pacientes estão lá e os primeiros nomes, para todo mundo ver. A contagem de poltronas ocupadas e livres não muda
3. **Toque na R:** com um paciente, abre direto a janela dele; com mais de um, abre a lista e você toca no nome
4. **Na Farmácia**, a mesma poltrona R fica amarela quando alguém lá precisa de preparo (não há punção: a espera conta do horário marcado). Toque na R, escolha o paciente e marque Preparar → Pronto, como nas poltronas; no Salão a R mostra o selo **SC pronto**
5. Na janela do paciente, use **Registrar Aplicação**. Ele fica **Concluído**; a mesma janela agenda a próxima sessão. Depois de agendada, ele sai da R (continua no Relatório)
6. Na tela **Hoje**, a mini-grade "Poltronas agora" também mostra a R

**Reverter para a veia (SC → IV).** Se o paciente precisar de medicação na veia (reação, intolerância), toque na R, abra a janela dele, escolha a poltrona em **Mover para poltrona (IV)** e confirme. O sistema:

- leva o paciente para a poltrona escolhida, em *Aguardando punção*, e ele segue o fluxo normal (Punção → QT → Retirada → Higienização);
- apaga o preparo da farmácia e a aplicação SC, porque a droga da veia é outra e a farmácia prepara de novo;
- anota a intercorrência "Revertido SC→IV", com a hora da aplicação SC, se houve; o que a farmácia tinha marcado fica na Auditoria.

---

## Farmácia — preparar o QT

1. Botão **Farmácia** (`/farmacia`), em qualquer navegador da rede local — não pede senha. É a mesma grade de poltronas do Salão
2. A cor mostra o que a farmácia tem a fazer:

| Cor | Quer dizer | Ao tocar |
|---|---|---|
| **Amarelo — Preparar** | O paciente foi puncionado; mostra há quanto tempo | Botão **Preparar**: marca o início do preparo |
| **Azul — Em preparo** | O QT está sendo preparado; mostra desde quando | Botão **Pronto**: avisa o salão que o QT está pronto |
| **Verde — Pronto** | O salão já vê o selo **QT pronto** | só **desfazer** |
| Cinza | Ainda não puncionado, QT já iniciada ou poltrona livre | nada |

3. No alto, a contagem: quantos para preparar, em preparo e prontos
4. Errou o toque? Na janela da poltrona, clique em **desfazer**
5. Quando a enfermagem registra a QT, a poltrona volta ao cinza: a farmácia terminou com aquele paciente

A tela se atualiza sozinha a cada 30 segundos, para mostrar as punções novas.

---

## Relatório

Escolha o dia no topo (abre no dia de hoje).

**Tempo de cada paciente.** Para cada etapa aparece *previsto → real*, e embaixo a diferença: **vermelho** = demorou mais, **verde** = terminou antes, cinza = no tempo.

| Coluna | Previsto | Real |
|---|---|---|
| Chegada | horário marcado | hora da punção (diferença = atraso) |
| Punção | tempo de punção até a QT do paciente | do registro da punção até o da QT |
| Farmácia | — (só o medido) | da punção até o **pronto**; embaixo, a **espera** (punção → início do preparo), o **preparo** (início → pronto) e **pronto → QT** (quanto o QT pronto esperou a enfermagem) |
| QT | tempo de QT do protocolo | do registro de QT até o de retirada |
| Total na poltrona | punção + QT | da punção até a retirada |

Na **Retaguarda (SC)**, a linha mostra o horário marcado → a hora da aplicação, e a Farmácia conta do horário marcado até o pronto; punção, QT e total na poltrona não se aplicam. O resumo do topo conta à parte quantos passaram pela Retaguarda, e a média por protocolo não inclui a Retaguarda.

Exemplo: total 4h00 → 5h00, **+60 min**; na mesma linha, punção **+30 min** mostra quanto desse atraso veio antes da QT. A coluna Farmácia ajuda a ver por quê: espera longa = fila na farmácia; pronto → QT longo = o QT pronto esperou a enfermagem. Etapa sem registro aparece como "não registrado".

**Média por protocolo (todos os dias).** Quanto cada protocolo costuma levar de verdade na punção, na farmácia e na QT. Com poucas sessões ainda não é confiável. Quando os números se firmarem, ajuste os tempos no cadastro do paciente (Configuração → Pacientes) — assim o previsto fica mais perto do real.

**Baixar planilha** gera o mesmo conteúdo em planilha, para arquivar.

---

## Dicas operacionais

**O sistema não limita.** Não há teto de pacientes por dia, vaga de walk-in nem horário proibido. Quem organiza o salão é a equipe; o sistema registra e mede.

**Paciente não confirmou mas apareceu.** Ele continua na lista do dia: é só escolher a poltrona em Hoje. A confirmação não tira ninguém da lista.

**Protocolo novo não está na lista.** Use "Outro protocolo..." no modal. Informe a duração estimada da QT para o previsto do relatório fazer sentido. Para entrar na lista fixa, o protocolo precisa ser adicionado em `scheduler.py` (`PROTOCOLO`) e `app.py` (`PROTOCOLO_LABEL`).

---

## Configuração — farmacêutica / coordenação

Acesse **Configuração** no menu. Cada aba tem as instruções na própria tela.

### Pacientes — carga inicial

Para cadastrar os pacientes que já estão em tratamento, a partir das fichas:

1. Preencha nome, protocolo e **data da próxima sessão** (obrigatórios) e, se já souber, o **horário** (dá para definir depois na Lista)
2. Em **Ciclos já feitos**, informe quantas sessões o paciente já fez antes do sistema (cada ida à poltrona conta 1) e o **total prescrito** — é o que permite ao sistema saber quando o tratamento termina
3. **Salvar e cadastrar o próximo**

A sessão já entra como agendada e aparece na Agenda. Cadastro errado → **Editar** na lista. **Remover** só funciona enquanto o paciente não tem sessão registrada no painel.

### Escala da equipe

Registro de quem trabalha em cada dia e horário. **Não limita nada** — o teto e as vagas que a tela mostra são só informativos.

- Escolha o dia da semana, ajuste horários e intervalo de cada profissional, **Salvar** na linha
- **+ Adicionar** inclui um profissional; **Remover** tira
- **Copiar** replica a escala de um dia para outros; **Restaurar escala padrão** volta ao original
- Um técnico do salão fica sempre na montagem da droga — o sistema já desconta; cadastre todos os técnicos

A tela mostra quantos técnicos, enfermeiros e higienizadores estão disponíveis em cada hora.

### Parâmetros

Número de poltronas (SUS, convênio, hematologia) — é o que aparece para escolher em Hoje — e o tempo entre o fim da QT e a saída do paciente. A Retaguarda (SC) não entra aqui: já vem pronta, sem limite. Os tempos de punção e de QT ficam no cadastro de cada paciente. Valor diferente do padrão fica destacado em amarelo; **Restaurar padrões** volta esses campos ao padrão.

Toda alteração em Configuração fica registrada na Auditoria.

---

## Segurança e LGPD

O sistema manipula dados de saúde — dado sensível pela LGPD. Veja `docs/lgpd.md` para as obrigações do hospital e do operador (desenvolvedor).

Regras básicas:
- Não compartilhe a senha de triagem com pessoas de fora do setor
- Não acesse o sistema em redes Wi-Fi públicas
- Faça backup diário (configure o cron — ver `docs/instalacao.md §7`)
- Em caso de incidente de segurança (acesso não autorizado, perda de dados), comunique a DPO do hospital
