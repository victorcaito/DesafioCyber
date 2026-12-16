# DesafioCyber
Neste repositório está a documentação do meu projeto prático sobre testes de intrusão e ataques de força bruta. O objetivo foi montar um ambiente controlado para entender na prática como funcionam as falhas de autenticação em serviços comuns e como proteger esses sistemas contra esse tipo de ataque.
Ambiente de Testes
Para realizar os testes de forma segura e isolada, configurei um laboratório local utilizando o VirtualBox com duas máquinas virtuais. De um lado deixei o Kali Linux como máquina atacante, utilizando a ferramenta Medusa para automatizar as tentativas, e do outro o Metasploitable 2 como alvo, por já vir com serviços vulneráveis como FTP, SMB e a aplicação web DVWA. Ambas as máquinas foram configuradas em rede interna (Host-Only), o que garante que todo o tráfego gerado fique restrito apenas às duas VMs, sem risco para a minha rede local ou para a internet.
Preparação das Wordlists
Antes de rodar os comandos, criei listas simples de usuários e senhas diretamente pelo terminal do Kali Linux para simular um cenário onde o atacante testa combinações comuns ou credenciais padrão.
<br>
cat << EOF > usuarios.txt
admin
msfadmin
user
root
service
EOF
<br>
cat << EOF > senhas.txt
123456
admin
password
msfadmin
qwerty
12345
EOF
<br>
Força Bruta no serviço FTP
Com o ambiente rodando e o IP da máquina alvo identificado como 192.168.56.101, comecei testando o protocolo FTP na porta 21. Como ele transmite dados em texto claro e estava sem bloqueio de tentativas, o Medusa conseguiu testar todas as combinações das minhas listas usando 4 threads simultâneas para agilizar o processo.
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 4
O ataque encontrou rapidamente a credencial válida msfadmin com a senha msfadmin, e eu validei o acesso conectando diretamente pelo terminal.
Ataque em Formulário Web (DVWA)
Para testar aplicações web, utilizei o DVWA hospedado no Metasploitable configurado no nível de segurança baixo. Como formulários funcionam via requisições HTTP, inspecionei o código da página de login para descobrir os nomes exatos dos campos (username e password) e a mensagem de erro retornada quando o login falha. Passei essas informações para o Medusa substituir as variáveis pelas minhas listas e identificar o acerto assim que a mensagem de erro deixasse de aparecer.
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M http -m DIR:/dvwa/login.php -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m DENY-SIGNAL:"Login failed"
Com esse comando, a ferramenta identificou o acesso padrão admin e password, permitindo entrar no painel da aplicação.
Enumeração e Password Spraying em SMB
O protocolo SMB é muito usado para compartilhamento de arquivos na rede e costuma ser um alvo frequente em ambientes corporativos. Em vez de testar várias senhas para um único usuário, apliquei a técnica de Password Spraying, que consiste em testar uma única senha comum contra vários usuários diferentes para evitar o bloqueio rápido de contas. Primeiro validei os usuários existentes na máquina usando o enum4linux e depois rodei o Medusa passando uma senha fixa com o parâmetro em minúsculo.
enum4linux -U 192.168.56.101

medusa -h 192.168.56.101 -U usuarios.txt -p msfadmin -M smbnt
O módulo smbnt confirmou o acesso válido para o usuário msfadmin, mostrando na prática como senhas padrão facilitam o acesso indevido na rede.
Como Prevenir e Mitigar esses Ataques
Entender como o ataque funciona deixa claro o que precisa ser feito para proteger um ambiente real. O primeiro passo é exigir políticas de senhas fortes e eliminar qualquer credencial padrão de fábrica. Além disso, é fundamental configurar o bloqueio temporário de contas ou de endereços IP após poucas tentativas falhas, o que pode ser feito no Linux usando ferramentas como o Fail2Ban para monitorar os logs e barrar o atacante automaticamente.
Também faz muita diferença ativar a autenticação multifator (MFA), pois mesmo que uma senha vaze ou seja descoberta, o invasor não consegue entrar sem o segundo fator. Em formulários web, adicionar um CAPTCHA após alguns erros já quebra a automação de ferramentas como o Medusa. Por fim, serviços inseguros e antigos devem ser desativados ou substituídos, trocando o FTP tradicional por SFTP e desabilitando versões antigas do protocolo SMB.
<br>
<hr>
Conclusão
Realizar esse laboratório consolidou na prática como ferramentas automatizadas exploram configurações padrão e senhas fracas em questão de segundos. Ficou evidente que a segurança de um sistema depende muito do básico bem feito, unindo boas políticas de senhas, monitoramento constante de logs e limitação nas tentativas de autenticação.
