# Como criar um servidor Shiny no Linux

*Guia de implantação · atualizado em 25 de agosto de 2026*

> [!TIP]
> Para ambiente institucional ou de produção, use uma máquina Linux dedicada (Ubuntu 22.04/24.04 LTS ou RHEL 8+) com Shiny Server atrás do Nginx e HTTPS. Em Windows Server, prefira hospedar uma VM Linux; o Shiny Server não possui suporte nativo oficial para Windows.

Tutorial passo a passo para preparar o sistema, instalar R e Shiny Server, publicar um aplicativo, configurar domínio e HTTPS, controlar permissões, registrar logs, atualizar dependências e diagnosticar falhas.

## Sumário

- [1. Escolha da arquitetura](#1-escolha-da-arquitetura)
- [2. Arquitetura recomendada](#2-arquitetura-recomendada)
- [3. Pré-requisitos](#3-pré-requisitos)
- [4. Instalação no Ubuntu Linux](#4-instalação-no-ubuntu-linux)
- [5. Publicar o primeiro aplicativo](#5-publicar-o-primeiro-aplicativo)
- [6. Configuração do Shiny Server](#6-configuração-do-shiny-server)
- [7. Nginx como proxy reverso](#7-nginx-como-proxy-reverso)
- [8. HTTPS com Let's Encrypt](#8-https-com-lets-encrypt)
- [9. Firewall e segurança](#9-firewall-e-segurança)
- [10. Windows Server: opções](#10-windows-server-opções)
- [11. Atualização e implantação controlada](#11-atualização-e-implantação-controlada)
- [12. Monitoramento, capacidade e backup](#12-monitoramento-capacidade-e-backup)
- [13. Diagnóstico rápido](#13-diagnóstico-rápido)
- [14. Checklist de entrada em produção](#14-checklist-de-entrada-em-produção)
- [15. Referências](#15-referências)

## 1. Escolha da arquitetura

| Cenário | Solução indicada | Observação |
| --- | --- | --- |
| Produção em órgão/empresa | Linux + Shiny Server + Nginx | Caminho mais simples, documentado e previsível. |
| Servidor físico com Windows | VM Hyper-V com Ubuntu Server | Mantém Windows como host e o serviço Shiny em Linux suportado. |
| Teste interno no Windows | WSL2 + Ubuntu | Útil para laboratório; exige atenção à rede, reinício e serviço. |
| Sem administrar servidor | shinyapps.io ou Posit Connect Cloud | Infraestrutura gerenciada; custos e regras variam. |
| Autenticação e governança corporativa | Posit Connect em Linux | Produto comercial; Shiny Server Pro não é mais vendido a novos clientes. |

> [!NOTE]
> **Compatibilidade oficial.** A documentação atual informa suporte do Shiny Server somente a Linux: Ubuntu 22.04 LTS ou superior, RHEL 8 ou superior e SUSE Linux Enterprise Server 15 SP7. Verifique novamente a matriz antes de instalar, pois versões mudam.

## 2. Arquitetura recomendada

### Fluxo de acesso

**Usuário** → HTTPS (porta 443) → **Nginx** → **Shiny Server** (`127.0.0.1:3838`) → **Processo R** → **Bancos e arquivos**

- O Nginx recebe o domínio e o certificado TLS.
- A porta 3838 fica restrita ao próprio servidor ou à rede interna.
- O Shiny Server inicia e supervisiona os processos R.
- Cada aplicativo fica em uma pasta dentro de /srv/shiny-server.

## 3. Pré-requisitos

- Servidor Linux 64 bits atualizado; exemplo principal: Ubuntu Server 22.04 ou 24.04 LTS.
- Acesso administrativo por sudo e, de preferência, SSH com chave.
- DNS apontando um domínio, por exemplo shiny.seudominio.gov.br, para o IP público ou privado.
- Portas 22 (administração), 80 (emissão/redirecionamento) e 443 (HTTPS) definidas no firewall.
- Código do aplicativo testado localmente e lista das dependências R e de sistema.

> [!IMPORTANT]
> **Antes de começar.** Faça snapshot/backup da VM, registre os responsáveis e confirme se o painel será público, restrito à rede/VPN ou autenticado.

## 4. Instalação no Ubuntu Linux

### 4.1 Atualizar o sistema

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget gdebi-core build-essential libcurl4-openssl-dev libssl-dev libxml2-dev
```

### 4.2 Instalar o R

O Posit recomenda adicionar o repositório CRAN para obter uma versão recente do R. Siga as instruções do CRAN correspondentes à sua versão do Ubuntu e, depois, instale:

```bash
sudo apt install -y r-base r-base-dev
R --version
```

> [!WARNING]
> **Atenção.** Não copie uma linha de repositório de outra versão do Ubuntu. Confirme com lsb_release -cs e use as instruções oficiais do CRAN.

### 4.3 Instalar o Shiny Server

Na data deste tutorial, a documentação do Posit apresenta o pacote 1.5.23.1030. Antes da instalação, confirme o pacote mais recente na página oficial.

```bash
cd /tmp
wget https://download3.rstudio.org/ubuntu-20.04/x86_64/shiny-server-1.5.23.1030-amd64.deb
sudo gdebi shiny-server-1.5.23.1030-amd64.deb
```

### 4.4 Instalar o pacote shiny para o usuário do serviço

```bash
sudo su - shiny
R
```

```r
install.packages("shiny", repos = "https://cran.r-project.org")
q("no")
```

```bash
exit
```

### 4.5 Verificar o serviço

```bash
sudo systemctl status shiny-server
sudo systemctl enable shiny-server
curl -I http://127.0.0.1:3838
```

Se a página padrão responder, acesse temporariamente http://IP_DO_SERVIDOR:3838. Depois de configurar o Nginx, não exponha essa porta à internet.

## 5. Publicar o primeiro aplicativo

### 5.1 Estrutura mínima

```text
meu-painel/
├── app.R
├── R/
├── www/
├── dados/
└── renv.lock
```

### 5.2 Testar antes de publicar

```bash
R -e "shiny::runApp('/caminho/meu-painel', host='127.0.0.1', port=4040)"
```

### 5.3 Copiar e ajustar permissões

```bash
sudo mkdir -p /srv/shiny-server/meu-painel
sudo rsync -av --delete /caminho/meu-painel/ /srv/shiny-server/meu-painel/
sudo chown -R shiny:shiny /srv/shiny-server/meu-painel
sudo find /srv/shiny-server/meu-painel -type d -exec chmod 750 {} \;
sudo find /srv/shiny-server/meu-painel -type f -exec chmod 640 {} \;
```

> [!IMPORTANT]
> **Banco de dados.** Não grave senhas no app.R. Use variáveis de ambiente, arquivo protegido fora da pasta publicada ou um cofre de segredos. Conceda ao usuário do banco apenas os privilégios necessários.

### 5.4 Restaurar dependências com renv

```bash
sudo -u shiny R -e "install.packages('renv', repos='https://cran.r-project.org')"
sudo -u shiny R -e "renv::restore(project='/srv/shiny-server/meu-painel', prompt=FALSE)"
```

A aplicação ficará normalmente em http://IP:3838/meu-painel/.

## 6. Configuração do Shiny Server

Edite /etc/shiny-server/shiny-server.conf. Uma configuração simples é:

```text
run_as shiny;

server {
  listen 3838 127.0.0.1;

  location / {
    site_dir /srv/shiny-server;
    log_dir /var/log/shiny-server;
    directory_index off;
  }
}
```

Validar e reiniciar:

```bash
sudo systemctl restart shiny-server
sudo systemctl status shiny-server
sudo journalctl -u shiny-server -n 100 --no-pager
```

> [!NOTE]
> **Nota sobre logs.** A opção preserve_logs true ajuda durante diagnóstico, mas pode acumular arquivos rapidamente. Ative temporariamente e mantenha rotação de logs.

## 7. Nginx como proxy reverso

### 7.1 Instalar

```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

### 7.2 Criar o site

```bash
sudo nano /etc/nginx/sites-available/shiny
```

```nginx
map $http_upgrade $connection_upgrade {
  default upgrade;
  ''      close;
}

server {
  listen 80;
  server_name shiny.seudominio.gov.br;

  location / {
    proxy_pass http://127.0.0.1:3838;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 600s;
    proxy_send_timeout 600s;
    proxy_buffering off;
  }
}
```

### 7.3 Ativar e validar

```bash
sudo ln -s /etc/nginx/sites-available/shiny /etc/nginx/sites-enabled/shiny
sudo nginx -t
sudo systemctl reload nginx
```

> [!IMPORTANT]
> **WebSocket.** Os cabeçalhos Upgrade e Connection são essenciais. Sem eles, a interface pode carregar, mas perder a conexão ou não atualizar saídas reativas.

## 8. HTTPS com Let's Encrypt

Com o DNS já apontando para o servidor e a porta 80 acessível:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d shiny.seudominio.gov.br
sudo certbot renew --dry-run
```

- Mantenha somente 443 para usuários externos; deixe 3838 ligada ao localhost.
- Use certificados internos da organização quando o serviço estiver restrito à intranet.
- Confirme a renovação automática e monitore sua falha antes do vencimento.

## 9. Firewall e segurança

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw status verbose
```

- Não execute o Shiny Server como root.
- Restrinja SSH por IP/VPN quando possível e desative login administrativo por senha.
- Atualize o sistema e pacotes R em janela controlada, com teste e possibilidade de rollback.
- Proteja arquivos de dados e segredos; o usuário shiny precisa apenas de leitura, salvo pastas explicitamente graváveis.
- Para autenticação robusta, considere VPN/proxy corporativo, Posit Connect ou outro gateway de identidade.

> [!NOTE]
> **Edição Open Source.** O Shiny Server Open Source não oferece, por si só, o conjunto corporativo de autenticação e governança do Posit Connect. Não publique dados restritos apenas escondendo a URL.

## 10. Windows Server: opções

### Opção A — VM Linux no Hyper-V (recomendada)

- Ative a função Hyper-V e crie uma VM Ubuntu Server LTS.
- Atribua IP fixo ou reserva DHCP e defina os recursos de CPU, RAM e disco.
- Execute as etapas Linux deste tutorial dentro da VM.
- No firewall e no DNS, direcione 80/443 para a VM; mantenha 3838 privada.
- Inclua a VM na política institucional de backup, monitoramento e atualização.

> [!NOTE]
> **Por que esta é a melhor opção.** Você mantém o Windows como plataforma física, mas executa o Shiny Server no sistema oficialmente suportado. Isso reduz soluções artesanais e facilita suporte.

### Opção B — WSL2 com Ubuntu (laboratório ou uso interno)

```powershell
wsl --install -d Ubuntu
```

Dentro do Ubuntu, habilite o systemd em /etc/wsl.conf:

```ini
[boot]
systemd=true
```

Depois, encerre e reinicie o WSL no PowerShell:

```powershell
wsl --shutdown
```

Instale R e Shiny Server seguindo a seção Linux. Para produção, valide cuidadosamente inicialização após reboot, encaminhamento de portas, IP do WSL, firewall, backup e atualização. O suporte oficial do Shiny Server continua sendo para o Linux executado dentro do WSL, não para Windows nativo.

### Opção C — execução nativa personalizada no Windows

É possível iniciar um aplicativo com Rscript em uma porta fixa e mantê-lo como serviço do Windows usando um gerenciador de serviços, colocando IIS/ARR na frente. Contudo, isso não equivale ao Shiny Server e exige que sua equipe gerencie reinício, logs, múltiplos aplicativos, WebSocket, identidade do serviço e atualizações.

```powershell
Rscript.exe -e "shiny::runApp('C:/shiny/meu-painel', host='127.0.0.1', port=3838)"
```

- No IIS, instale URL Rewrite e Application Request Routing (ARR), habilite proxy e crie regra para http://127.0.0.1:3838.
- Habilite encaminhamento de WebSocket e preserve Host/X-Forwarded-*.
- Execute R sob uma conta de serviço com permissões mínimas e recuperação automática.
- Use essa opção apenas se a política impedir VM Linux e houver equipe capaz de sustentar a solução.

> [!IMPORTANT]
> **Importante.** Não procure um instalador oficial do Shiny Server para Windows: a documentação do produto declara suporte somente a Linux.

## 11. Atualização e implantação controlada

### Fluxo sugerido

- Desenvolva e teste em ambiente separado, com renv.lock versionado.
- Faça backup do aplicativo atual e de arquivos de configuração.
- Copie a nova versão para uma pasta temporária no mesmo sistema de arquivos.
- Restaure dependências e execute um teste de inicialização como usuário shiny.
- Troque as pastas de forma atômica ou use um link simbólico de release.
- Crie/atualize restart.txt para reiniciar a aplicação na próxima conexão, ou reinicie o serviço em janela aprovada.
- Faça teste funcional e monitore logs, CPU, RAM e conexões.

```bash
sudo -u shiny touch /srv/shiny-server/meu-painel/restart.txt
sudo tail -n 100 /var/log/shiny-server/*.log
```

## 12. Monitoramento, capacidade e backup

| Item | O que monitorar | Ação mínima |
| --- | --- | --- |
| Serviço | systemctl e reinícios | Alerta se inactive/failed. |
| Aplicativo | HTTP, WebSocket e fluxo crítico | Teste sintético periódico. |
| Recursos | RAM, CPU, disco e processos R | Alertas e limites definidos. |
| Logs | Erros R, Nginx e systemd | Rotação e retenção institucional. |
| Certificado | Validade e renovação | Alerta com antecedência. |
| Dados | Arquivos, banco e segredos | Backup cifrado e teste de restauração. |

O Shiny mantém estado por sessão e processos R podem consumir muita memória. Faça teste de carga com o fluxo real e evite dimensionar apenas pelo número de acessos à página inicial.

## 13. Diagnóstico rápido

| Sintoma | Verificação | Causa comum |
| --- | --- | --- |
| 502 no Nginx | curl 127.0.0.1:3838; systemctl status | Serviço parado ou porta incorreta. |
| App abre e desconecta | Console do navegador e proxy | WebSocket não encaminhado. |
| Erro de pacote | Log do app e .libPaths() | Pacote não instalado para o usuário shiny. |
| Permission denied | namei -l e ls -la | Usuário shiny sem acesso ao arquivo/pasta. |
| Funciona no RStudio, não no servidor | Variáveis, caminhos e diretório de trabalho | Dependência oculta ou caminho absoluto local. |
| Lentidão com vários usuários | CPU/RAM/processos e perfil do código | Cálculo bloqueante, consulta lenta ou memória insuficiente. |

```bash
sudo journalctl -u shiny-server -f
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/shiny-server/*.log
sudo -u shiny R -e "sessionInfo(); .libPaths()"
```

## 14. Checklist de entrada em produção

- [ ] DNS e certificado HTTPS validados.
- [ ] Porta 3838 não exposta publicamente.
- [ ] WebSocket testado por proxy e firewall.
- [ ] Aplicação inicia como usuário shiny, sem depender do perfil pessoal do desenvolvedor.
- [ ] renv.lock ou inventário de versões mantido.
- [ ] Segredos fora do código e do repositório.
- [ ] Backup e restauração testados.
- [ ] Logs com rotação e alertas.
- [ ] Teste funcional e de carga realizado.
- [ ] Responsáveis, janela de manutenção e procedimento de rollback documentados.
- [ ] Acesso a dados revisado segundo a política institucional.

## 15. Referências

- [Posit — Shiny Server Administrator's Guide](https://docs.posit.co/shiny-server/)
- [Posit — Platform Support](https://docs.posit.co/platform-support.html)
- [Posit — Hosting and deployment for Shiny](https://shiny.posit.co/r/deploy.html)
- [Posit — Run Shiny applications via Linux command line](https://docs.posit.co/troubleshooting/articles/run-shiny-applications-via-the-linux-command-line.html)
- [CRAN — R for Ubuntu](https://cran.r-project.org/bin/linux/ubuntu/)
- [Nginx — WebSocket proxying](https://nginx.org/en/docs/http/websocket.html)
- [Certbot — Instructions](https://certbot.eff.org/instructions)
- [Microsoft — Install WSL](https://learn.microsoft.com/windows/wsl/install)
- [Microsoft — Hyper-V on Windows Server](https://learn.microsoft.com/windows-server/virtualization/hyper-v/get-started/install-hyper-v)
- [Microsoft — Application Request Routing](https://learn.microsoft.com/iis/extensions/configuring-application-request-routing-arr/creating-a-forward-proxy-using-application-request-routing)
- [renv — Introduction](https://rstudio.github.io/renv/articles/renv.html)

### Notas de uso

Os comandos devem ser adaptados à distribuição, política de segurança, proxy corporativo, versões aprovadas e topologia da organização. Valide sempre os downloads e requisitos nas páginas oficiais antes de executar em produção.
