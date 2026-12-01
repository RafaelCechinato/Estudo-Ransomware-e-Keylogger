# Estudo de Ransomware e Keylogger

Projeto prático em Python simulando o comportamento de um **ransomware** e de um **keylogger** em ambiente controlado, com o objetivo de entender na prática como esses malwares funcionam e refletir sobre estratégias de defesa.

> ⚠️ **Uso exclusivamente educacional.** Todo o código foi executado apenas sobre arquivos de teste criados para este projeto, dentro de uma pasta isolada (`test_files/`). Nenhum sistema, rede ou dado de terceiros foi afetado. Este material não deve ser usado para fins maliciosos.

## Estrutura do repositório

```
Estudo-Ransomware-e-Keylogger/
├── Malware/
│   ├── ransomware.py          # Script que criptografa os arquivos de teste
│   ├── descriptografar.py     # Script que reverte a criptografia
│   ├── chave.key              # Chave simétrica gerada pelo Fernet
│   ├── LEIA ISSO.txt          # Mensagem de "resgate" gerada pelo ransomware
│   └── test_files/            # Arquivos de teste usados na simulação
│       ├── dados_confidenciais.txt
│       └── senhas.txt
├── Keylogger/
│   ├── keylogger.pyw          # Captura de teclas e grava em log.txt
│   ├── keylogger_email.py     # Variante que envia o log por e-mail periodicamente
│   └── log.txt                # Exemplo de log gerado durante o teste
└── docs/
    └── Relatório - Simulação de Ransomware e Keylogger.pdf   # Relatório completo do projeto
```

## 1. Ransomware Simulado

Os scripts estão em [`Malware/`](./Malware).

### Como funciona

`ransomware.py` usa a biblioteca [`cryptography`](https://cryptography.io/) (classe `Fernet`, que implementa AES simétrico autenticado) para:

1. Gerar uma chave de criptografia (`gerar_chave`) e salvá-la em `chave.key`;
2. Percorrer a pasta `test_files/` em busca de arquivos (`encontrar_arquivos`);
3. Criptografar o conteúdo de cada arquivo encontrado (`criptografar_arquivo`), sobrescrevendo-o;
4. Gerar uma mensagem de "resgate" em `LEIA ISSO.txt` (`criar_mensagem_resgate`).

`descriptografar.py` faz o processo inverso: lê a `chave.key` e restaura o conteúdo original dos arquivos em `test_files/`.

### Executar

```bash
pip install cryptography

cd Malware
python ransomware.py        # criptografa os arquivos de test_files/
python descriptografar.py   # restaura os arquivos originais
```

### Evidência do teste

**Antes** da execução, os arquivos de teste continham texto legível (ex.: `senhas.txt`, `dados_confidenciais.txt`).

**Depois** da execução, o mesmo conteúdo foi substituído por um token Fernet (ex.: `gAAAAABn...`), ilegível sem a chave correta, e o arquivo `LEIA ISSO.txt` passou a conter a mensagem de resgate simulada.

Capturas de tela do antes/depois e a análise detalhada estão no [relatório completo](./docs/Relatório%20-%20Simulação%20de%20Ransomware%20e%20Keylogger.pdf).

## 2. Keylogger Simulado

Os scripts estão em [`Keylogger/`](./Keylogger).

### Como funciona

`keylogger.pyw` usa a biblioteca [`pynput`](https://pynput.readthedocs.io/) para interceptar eventos de teclado do sistema operacional (`keyboard.Listener`) e gravar cada tecla pressionada em `log.txt`, incluindo tratamento para teclas especiais (espaço, enter, tab, backspace, esc) e ignorando modificadores (shift, ctrl, alt, caps lock). A extensão `.pyw` evita a abertura de um console visível ao ser executado, tornando a captura mais discreta.

`keylogger_email.py` é uma variante que, em vez de gravar em arquivo, acumula o texto digitado em memória e o envia por e-mail (via SMTP) a cada 60 segundos, usando `threading.Timer` para repetir o envio.

> As credenciais de e-mail em `keylogger_email.py` são apenas placeholders de exemplo e não devem ser usadas com uma senha real em texto plano em um projeto real — o ideal seria usar variáveis de ambiente ou um cofre de segredos.

### Executar

```bash
pip install pynput

cd Keylogger
python keylogger.pyw        # grava as teclas em log.txt
# ou
python keylogger_email.py   # envia o log periodicamente por e-mail
```

### Evidência do teste

O arquivo [`log.txt`](./Keylogger/log.txt) mostra a captura de um texto digitado durante o teste ("vou pedir uma pizza hoje, você quer um pouco?"), incluindo o registro de uma tecla especial (seta) em meio à digitação — demonstrando que o keylogger captura corretamente tanto caracteres comuns quanto teclas não alfanuméricas.

## 3. Reflexão sobre Defesa e Prevenção

A simulação deixa claro que a defesa eficaz contra ransomware e keyloggers depende de camadas complementares, e não de uma única solução:

- **Antivírus/Antimalware:** detecção por assinatura e comportamento, capaz de bloquear executáveis maliciosos antes da execução ou interromper atividades suspeitas (ex.: criptografia em massa de arquivos, hooks globais de teclado).
- **Firewall:** controla o tráfego de rede e pode impedir a comunicação do malware com o exterior — essencial para bloquear a exfiltração de dados capturados por um keylogger (como no envio por e-mail) ou o contato com servidores de comando e controle de um ransomware.
- **Conscientização do usuário:** a maioria das infecções começa por engenharia social (phishing, anexos e links maliciosos). Treinamento contínuo para reconhecer tentativas de phishing e evitar executar arquivos não confiáveis é uma das defesas mais custo-efetivas.
- **Análise de padrões de comportamento (sandboxing/heurística):** ferramentas que observam o comportamento de programas em execução permitem identificar ameaças desconhecidas (zero-day) antes que causem dano, muitas vezes testando o código suspeito antes em um ambiente isolado.
- **Backups e menor privilégio:** backups periódicos e offline reduzem o impacto de um ransomware bem-sucedido, e a limitação de privilégios de usuários e processos reduz a superfície de ataque.

Uma análise completa, com teoria, evidências visuais de todos os testes e a discussão de defesa, está disponível em:
📄 [`docs/Relatório - Simulação de Ransomware e Keylogger.pdf`](./docs/Relatório%20-%20Simulação%20de%20Ransomware%20e%20Keylogger.pdf)

## Tecnologias utilizadas

- Python 3
- [`cryptography`](https://pypi.org/project/cryptography/) (Fernet / AES simétrico)
- [`pynput`](https://pypi.org/project/pynput/) (captura de eventos de teclado)
- `smtplib` (envio de e-mail via SMTP)

## Objetivos de aprendizagem

- Compreender o funcionamento prático de ransomware e keylogger;
- Identificar como esses malwares exploram vulnerabilidades técnicas e brechas humanas;
- Programar scripts simples em Python simulando ataques reais em ambiente controlado;
- Refletir sobre estratégias de defesa e prevenção contra malware.
