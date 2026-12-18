# Testes de Força Bruta com Kali Linux e Medusa

Neste repositório está a documentação do meu projeto prático sobre testes de intrusão e ataques de força bruta.
<br>
O objetivo foi montar um ambiente controlado para entender na prática como funcionam as falhas de autenticação em serviços comuns e como proteger esses sistemas contra esse tipo de ataque.

<hr>

## Ambiente de Testes

Para realizar os testes de forma segura e isolada, configurei um laboratório local utilizando o VirtualBox com duas máquinas virtuais.
<br>
De um lado deixei o Kali Linux como máquina atacante, utilizando a ferramenta Medusa para automatizar as tentativas, e do outro o Metasploitable 2 como alvo, por já vir com serviços vulneráveis como FTP, SMB e a aplicação web DVWA.
<br>
Ambas as máquinas foram configuradas em rede interna (Host-Only), o que garante que todo o tráfego gerado fique restrito apenas às duas VMs, sem risco para a minha rede local ou para a internet.

<hr>

## Preparação das Wordlists

Antes de rodar os comandos, criei listas simples de usuários e senhas diretamente pelo terminal do Kali Linux para simular um cenário onde o atacante testa combinações comuns ou credenciais padrão.
<br><br>

```bash
cat << EOF > usuarios.txt
admin
msfadmin
user
root
service
EOF

cat << EOF > senhas.txt
123456
admin
password
msfadmin
qwerty
12345
EOF
```

Força Bruta no serviço FTP
Com o ambiente rodando e o IP da máquina alvo identificado como 192.168.56.101, comecei testando o protocolo FTP na porta 21.

Como ele transmite dados em texto claro e estava sem bloqueio de tentativas, o Medusa conseguiu testar todas as combinações das minhas listas usando 4 threads simultâneas para agilizar o processo.

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 4
```
Ataque em Formulário Web (DVWA)
Para testar aplicações web, utilizei o DVWA hospedado no Metasploitable configurado no nível de segurança baixo.

Como formulários funcionam via requisições HTTP, inspecionei o código da página de login para descobrir os nomes exatos dos campos (username e password) e a mensagem de erro retornada quando o login falha.

Passei essas informações para o Medusa substituir as variáveis pelas minhas listas e identificar o acerto assim que a mensagem de erro deixasse de aparecer.

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M http -m DIR:/dvwa/login.php -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m DENY-SIGNAL:"Login failed"
```

Enumeração e Password Spraying em SMB
O protocolo SMB é muito usado para compartilhamento de arquivos na rede e costuma ser um alvo frequente em ambientes corporativos.

Em vez de testar várias senhas para um único usuário, apliquei a técnica de Password Spraying, que consiste em testar uma única senha comum contra vários usuários diferentes para evitar o bloqueio rápido de contas.

Primeiro validei os usuários existentes na máquina usando o enum4linux e depois rodei o Medusa passando uma senha fixa com o parâmetro em minúsculo.

```bash
enum4linux -U 192.168.56.101

medusa -h 192.168.56.101 -U usuarios.txt -p msfadmin -M smbnt
```

Como Prevenir e Mitigar esses Ataques
Entender como o ataque funciona deixa claro o que precisa ser feito para proteger um ambiente real.

O primeiro passo é exigir políticas de senhas fortes e eliminar qualquer credencial padrão de fábrica.

Além disso, configurar o bloqueio temporário de contas ou de endereços IP após poucas tentativas falhas, o que pode ser feito no Linux usando ferramentas como o Fail2Ban para monitorar os logs e barrar o atacante automaticamente.

Também faz muita diferença ativar a autenticação multifator (MFA), pois mesmo que uma senha vaze ou seja descoberta, o invasor não consegue entrar sem o segundo fator.

Em formulários web, adicionar um CAPTCHA após alguns erros já quebra a automação de ferramentas como o Medusa.

Por fim, serviços inseguros e antigos devem ser desativados ou substituídos, trocando o FTP tradicional por SFTP e desabilitando versões antigas do protocolo SMB.
Conclusão
Realizar esse laboratório consolidou na prática como ferramentas automatizadas exploram configurações padrão e senhas fracas em questão de segundos.


<hr>
<hr>


# Entendendo Ransomware, Keylogger e Medidas de Defesa

Neste repositório está a documentação do meu estudo sobre o funcionamento de duas das ameaças digitais mais comuns atualmente: Ransomware e Keylogger.
<br>
O objetivo foi compreender de forma teorica como esses malwares atuam, como exploram falhas humanas e técnicas, e principalmente como aplicar boas práticas de defesa para mitigar esses riscos no dia a dia.

<hr>

## Entendendo o Ransomware

O ransomware é um tipo de malware projetado para bloquear o acesso aos arquivos ou ao sistema da vítima, geralmente utilizando criptografia forte para tornar os dados ilegíveis.
<br>
Em um ataque real, o invasor costuma entrar no ambiente por meio de phishing, anexos maliciosos ou vulnerabilidades sem correção, e em seguida executa a criptografia dos arquivos locais e de rede.
<br>
Após o bloqueio, é exibida uma mensagem de resgate exigindo um pagamento para liberar a chave de descriptografia.
<br>
No estudo desse tema, analisei o conceito de criptografia simétrica com bibliotecas como a `cryptography` (Fernet) em Python, que mostra como a segurança dos dados depende inteiramente da proteção e do gerenciamento correto das chaves.

<hr>

## Entendendo o Keylogger

O keylogger é uma ferramenta de monitoramento que registra tudo o que é digitado no teclado, salvando essas informações em arquivos locais ou enviando os dados para um servidor remoto.
<br>
Esse tipo de ameaça é muito usado para roubo de credenciais, senhas bancárias e mensagens privadas, pois opera de forma silenciosa em segundo plano enquanto a vítima utiliza o computador normalmente.
<br>
Em análises defensivas, fica claro que o risco maior não está apenas na captura das teclas, mas na etapa de exfiltração dos dados, quando as informações coletadas tentam sair da rede sem que o usuário ou o sistema de segurança percebam.

<hr>

## Estratégias de Prevenção e Defesa

Compreender o comportamento dessas ameaças mostra que a proteção precisa ser feita em camadas, combinando ferramentas técnicas e conscientização humana.
<br>
Manter backups regulares e isolados da rede (como em nuvem ou discos externos desconectados) é a forma mais eficiente de recuperar dados em caso de ataque de ransomware sem precisar ceder a extorsões.
<br>
O uso de antivírus atualizado e soluções de EDR ajuda a identificar comportamentos suspeitos, como processos tentando alterar muitos arquivos rapidamente ou capturando eventos de teclado de forma indevida.
<br>
Configurar firewalls para monitorar e bloquear conexões de saída não autorizadas também dificulta que malwares consigam enviar dados roubados para fora do ambiente.
<br>
O uso de sandboxing permite testar arquivos e programas desconhecidos em um ambiente isolado antes de executá-los no sistema principal.
<br>
Por fim, a conscientização do usuário continua sendo essencial, já que grande parte das infecções começa com cliques em links falsos, downloads de fontes não confiáveis ou abertura de anexos suspeitos.

<hr>

## Exemplo 1: Criptografia e Descriptografia com Fernet

Para entender na prática o conceito de criptografia simétrica usado tanto em sistemas seguros quanto em simulações de laboratório, fiz um teste simples com a biblioteca `cryptography` (módulo Fernet).
<br>
Primeiro gerei uma chave e testei a criptografia e a descriptografia de uma mensagem em memória.
<br><br>

```python
from cryptography.fernet import Fernet

chave = Fernet.generate_key()
cipher = Fernet(chave)

mensagem = b"Arquivo de teste para estudo de criptografia"
criptografada = cipher.encrypt(mensagem)
descriptografada = cipher.decrypt(criptografada)

print("Original:", mensagem.decode())
print("Criptografada:", criptografada.decode())
print("Descriptografada:", descriptografada.decode())

