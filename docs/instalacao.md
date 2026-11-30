# Guia de instalação — CACON

Este documento é para quem vai instalar e manter o sistema. Público: TI do hospital ou desenvolvedor responsável pela implantação.

---

## Requisitos

| Requisito | Mínimo | Observação |
|---|---|---|
| Python | 3.13+ | |
| uv | qualquer | gerenciador de pacotes/ambientes |
| Sistema operacional | Linux ou macOS | Windows funciona mas não foi testado |
| Rede local | acesso por IP ou nome | todos os computadores do setor precisam alcançar o servidor |
| Porta | 8001 (padrão) | ajustável no comando de inicialização |

O sistema não precisa de banco externo, servidor de nuvem nem internet após a instalação. Tudo roda localmente em SQLite.

---

## 1. Instalar o uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Feche e abra o terminal depois. Verifique:

```bash
uv --version
```

---

## 2. Clonar o repositório

```bash
git clone https://github.com/pedr0-gomes/cacon-scheduler.git
cd cacon-scheduler
```

---

## 3. Criar o arquivo de configuração

```bash
cp config.example.py config.py
```

Abra `config.py` e edite:

```python
SENHA_TRIAGEM = "senha-do-enfermeiro"   # escolha uma senha forte
SESSION_SECRET = "string-aleatória-longa"
```

Para gerar um `SESSION_SECRET` seguro:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

> **Atenção:** `config.py` nunca deve ser commitado nem compartilhado. Ele está no `.gitignore` por padrão.

---

## 4. Instalar dependências

```bash
uv sync
```

---

## 5. Rodar o servidor

```bash
uv run uvicorn app:app --host 0.0.0.0 --port 8001
```

O banco de dados (`cacon.db`) é criado automaticamente na primeira execução.

Para descobrir o IP do servidor na rede local:

```bash
hostname -I
```

Os outros computadores do setor acessam pelo navegador:

```
http://<IP-do-servidor>:8001
```

---

## 6. Primeira configuração (pela tela, sem mexer no código)

Tudo que precisa ser ajustado ao seu centro fica em **⚙ Configuração** (canto direito do menu; pede a senha). Nesta ordem:

1. **Parâmetros** (`/configuracao/parametros`) — número de poltronas (SUS, convênio, hematologia) e o tempo de saída do paciente; os valores padrão servem para começar.
2. **Pacientes** (`/configuracao/pacientes`) — cadastre quem já está em tratamento, a partir das fichas: nome, protocolo, data da próxima sessão, quantos ciclos já foram feitos e, se souber, o horário. Os tempos de punção até a QT e de QT, sugeridos pelo protocolo, formam o **previsto** do Relatório. **Salvar e cadastrar o próximo** para ir em sequência.
3. **Escala da equipe** (`/configuracao/escala`) — opcional. É só registro de quem trabalha em cada dia; não limita a agenda nem a quantidade de pacientes.

Depois da carga inicial, o dia a dia acontece nas cinco telas do menu (Hoje, Salão, Farmácia, Agenda, Relatório) — ver [`uso.md`](uso.md). Pacientes novos entram pelo **+ Walk-in** (em Hoje, para o mesmo dia) ou pelo **+ Agendar paciente novo** (na Agenda, para um dia futuro).

**Campos recomendados no cadastro:**
- Número de prontuário (facilita busca)
- Telefone (para a confirmação de presença)
- Nome da mãe + data de nascimento (dois identificadores — ANVISA RDC 220/2004)

**Para testar antes dos dados reais:** `uv run python seed.py` cria pacientes fictícios (ontem concluído, hoje em andamento, próximos dias na Agenda). Num servidor que vai receber dados reais, rode o seed só numa cópia de teste.

> **LGPD:** o banco contém dados de saúde (dado sensível, Art. 11 LGPD). Leia o [`lgpd.md`](lgpd.md) antes de qualquer dado real entrar no sistema.

---

## 7. Backup automático

O script `backup.py` copia o banco com timestamp e mantém os últimos 30. Rodar manualmente:

```bash
uv run python backup.py
```

Para backup automático diário às 2h, adicione ao cron do servidor:

```bash
crontab -e
```

Adicione a linha (ajuste o caminho):

```
0 2 * * * cd /caminho/cacon-scheduler && uv run python backup.py >> /var/log/cacon-backup.log 2>&1
```

Os backups ficam em `backups/cacon_AAAA-MM-DD_HHMMSS.db`.

---

## 8. Rodar como serviço (Linux)

Para o servidor iniciar automaticamente com o sistema operacional, crie um serviço systemd:

```bash
sudo nano /etc/systemd/system/cacon.service
```

Conteúdo (ajuste os caminhos e o usuário):

```ini
[Unit]
Description=CACON Scheduler
After=network.target

[Service]
User=<usuario>
WorkingDirectory=/caminho/cacon-scheduler
ExecStart=/home/<usuario>/.local/bin/uv run uvicorn app:app --host 0.0.0.0 --port 8001
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Ativar:

```bash
sudo systemctl daemon-reload
sudo systemctl enable cacon
sudo systemctl start cacon
sudo systemctl status cacon
```

---

## 9. Migração para PostgreSQL (opcional, futuro)

O sistema usa SQLite por padrão — adequado para o volume do CACON. Se o hospital já tiver um servidor PostgreSQL e quiser migrar, veja `docs/migrar-postgres.md`.

---

## 10. Ajustar os tempos previstos

Os tempos de cada paciente — **punção até a QT** e **QT** — ficam no cadastro dele (Configuração → Pacientes). Em **Configuração → Parâmetros** ficam o número de poltronas e o tempo entre o fim da QT e a saída. Tudo fica gravado no banco — não é preciso editar código nem reiniciar o servidor.

Depois de 2–4 semanas de uso, abra o **Relatório → Média por protocolo**: ele mostra quanto cada protocolo leva de verdade. Ajuste os tempos para o previsto ficar perto do real.

> Rode o servidor com **um único processo** (o comando do §5, sem `--workers`): os parâmetros ficam em memória e são recarregados do banco a cada alteração.

---

## 11. Atualizar uma instalação existente

```bash
cd /caminho/cacon-scheduler
uv run python backup.py        # backup antes de atualizar
git pull
uv sync
sudo systemctl restart cacon   # ou pare e rode de novo o comando do §5
```

O banco (`cacon.db`) é preservado: tabelas e colunas novas são criadas automaticamente no start, sem apagar dados.

### Atualização de novembro/2026 — o que muda para quem usa

Esta versão troca o agendamento automático pela gestão manual. **Nenhum dado se perde**; o que muda na tela:

- **Menu com quatro telas:** Hoje (era Triagem), Salão (era Painel), Agenda (era Lista; absorveu Confirmação e Horizonte) e Relatório. A Configuração fica no canto direito. Endereços antigos (`/confirmacao`, `/horizonte`) levam à Agenda.
- **Ninguém é mais limitado:** sem teto de pacientes por dia, sem vagas de walk-in, sem horário proibido. Horário e poltrona são escolhidos pela equipe.
- **Horário na Agenda, poltrona em Hoje.** Os pacientes já cadastrados aparecem na Agenda **sem horário** (campo em amarelo) — marque o horário de cada um. No dia, eles aparecem em Hoje, em *Aguardando poltrona*.
- **Relatório:** mostra o tempo de cada paciente, previsto → real, por etapa. Para funcionar, o Salão precisa registrar punção, QT e retirada.
- Guia completo: [`uso.md`](uso.md).

### Atualização do fim de novembro/2026 (Farmácia) — o que muda para quem usa

A pedido da farmácia. **Nenhum dado se perde.**

- **Punção e pré-QT viraram uma etapa só.** No Salão, o botão é **Punção**: o técnico punciona e instala a pré-QT numa ação. Some a situação "Em pré-QT"; depois da punção o paciente fica **Puncionado** até a QT.
- **Um tempo só até a QT.** No cadastro do paciente, o campo "Pré-QT" virou **Punção até a QT** (sem pré-QT 10 min, curta 25, padrão 45, longa com hidratação 100). Os 10 min que antes ficavam entre a pré-QT e a QT já estão somados, então o total previsto não muda.
- **Tela nova: Farmácia** (`/farmacia`, sem senha, como o Salão). Mostra a mesma grade de poltronas: amarelo = puncionado, **Preparar**; azul = **Em preparo**; verde = **Pronto**. Ao marcar Pronto, o Salão mostra o selo **QT pronto** na poltrona. Instale num computador ou tablet da farmácia.
- **Salão e Farmácia se atualizam sozinhos** a cada 30 segundos.
- **Relatório:** a coluna Pré-QT virou **Punção** (da punção até a QT) e entrou a coluna **Farmácia** (da punção até o pronto, com a espera e o preparo). Atendimentos antigos continuam no relatório.
- **Parâmetros** ficou só com as poltronas e o tempo de saída. Os campos de capacidade e de tempos do algoritmo antigo saíram da tela.


### Atualização de dezembro/2026 (Retaguarda) — o que muda para quem usa

A pedido da farmácia. **Nenhum dado se perde** e o banco não muda.

- **Retaguarda para medicação subcutânea (SC).** Em Hoje, no seletor de poltrona, há a opção **Retaguarda (SC, sem poltrona)**. Esses pacientes ficam na **poltrona R**, que aparece na grade do Salão, da Farmácia e de Hoje e **não conta como poltrona ocupada**; tocar nela abre quem está lá. Não é preciso criar nada nos Parâmetros.
- **Fluxo SC:** a Farmácia marca Preparar → Pronto (sem esperar punção) e o Salão registra a **Aplicação**.
- **Reverter para a veia:** na janela do paciente (pela poltrona R), **Mover para poltrona (IV)** leva o paciente para uma poltrona real. O preparo e a aplicação SC são apagados e ficam anotados como intercorrência.
- **Relatório:** contagem própria da Retaguarda; a média por protocolo não a inclui.
