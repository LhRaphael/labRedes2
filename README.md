Pular para o conteúdo principal
Google Sala de Aula
Sala de Aula
110215 - TEC.0601 - Laboratório de Redes de Computadores - Graduação [50 h/60 Aulas]
Mural
Atividades
Pessoas
Atividade VIII - QUICompare expandidaAtividades de 110215 - TEC.0601 - Laboratório de Redes de Computadores - Graduação [50 h/60 Aulas] – Sala de Aula
Filtro de tópicosFiltro de tópicosFiltro de tópicos
Todos os temas
Nenhum tema
Atividade
assignment
BONUS
Sem data de entrega
1 - Apresentação da Disciplina
Material
book
Apresentação da Disciplina
Item postado: 19 de mar.
2 - Introdução à Avaliação de Desempenho
Material
book
2 - Introdução à Avaliação de Desempenho
Item postado: 19 de mar.
3 - Variáveis de Decisão
Material
book
3 - Variáveis de Decisão
Item postado: 10 de abr.
4 - Médias e Variabilidade
Material
book
4 - Médias e Variabilidade
Item postado: 22 de mai.
6 - Autossimilaridade e Fractais
Material
book
Aula X - Auto-similaridade e Fractais
Última edição: 22 de mai.
7 - QUICompare
Material
book
VIII - QUICompare
Item postado: Ontem
Este tutorial apresenta uma ferramenta de medição híbrida (ativa e passiva) chamada de QUICompare. O link das VMs está abaixo.
TUTORIAL_QUICompare_v4.7.3.md
Texto

QUICompare.ova
Desconhecido

Ubuntu26s.ova
Desconhecido

# Instituto Federal do Sertão Paraibano (IFSPB)
## Campus Cajazeiras — Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas
### Disciplina: Laboratório de Redes de Computadores - 2026.1
**Professor:** Daladier Júnior, PhD  
**Contato:** daladierjr@{gmail.com,ifpb.edu.br}  
**Ferramenta:** QUICompare v4.7  
**Tema:** Benchmark ativo/passivo de HTTP/2 e HTTP/3/QUIC com análise fractal, séries temporais e matriz de decisão experimental

---
## 1. Objetivo metodológico do QUICompare

O **QUICompare** foi concebido para observar, comparar e ranquear alternativas dentro de uma cadeia experimental de prestação de serviços em redes virtuais. Em vez de medir somente vazão média, a ferramenta procura identificar qual alternativa apresenta, **ao longo do tempo**, o melhor padrão de tráfego, latência e consumo computacional.

Entre as variáveis comparáveis estão:

- algoritmos de controle de congestionamento TCP, como `cubic`, `reno`, `bbr`, `vegas`, `westwood`, `htcp`, entre outros;
- quantidade de vCPU e vRAM atribuída às VMs;
- hipervisor usado na infraestrutura experimental, como Proxmox, XCP-ng, VMware ESXi, OpenStack ou hipervisores de tipo II;
- interface de rede virtual, bridge, driver paravirtualizado e caminho L3/L4;
- servidor web, incluindo Apache2, NGINX HTTP/2 e NGINX HTTP/3/QUIC;
- versão do protocolo HTTP, porta, camada L4 efetiva e modo de geração de carga;
- padrões fractais do tráfego, `hurst_rs`, dimensão fractal via madograma, `alpha_tail_shape`, latência, jitter, CPU e perda de pacotes quando PCAP estiver disponível.

A motivação surgiu de limitações encontradas em ferramentas clássicas de benchmark, como **ApacheBench (`ab`)**, testes isolados com **curl**, ferramentas QUIC específicas como **quiche/h3load**, e scripts manuais com `ffmpeg`. Em geral, essas ferramentas são úteis para casos pontuais, mas não resolvem simultaneamente os seguintes problemas: manter comparabilidade entre HTTP/2 e HTTP/3, consumir mídia realista, capturar PCAP no DUT, gerar séries temporais, calcular métricas fractais e exportar uma matriz pronta para decisão experimental.



### QUIC/UDP, buffers do kernel Linux e algoritmos TCP CC

Embora HTTP/3/QUIC trafegue sobre UDP, o experimento continua atravessando a pilha IP, filas, buffers, disciplina de enfileiramento, driver virtual, bridge/NAT do hipervisor e limites de socket do Linux. Portanto, mesmo quando a aplicação usa QUIC/UDP, o desempenho observado pode ser influenciado por parâmetros do kernel, como buffers de recepção/transmissão, `net.core.rmem_max`, `net.core.wmem_max`, `net.ipv4.udp_mem`, offloads da NIC virtual, MTU, filas do Docker e políticas de escalonamento da VM.

Além disso, em um DUT que publica simultaneamente serviços HTTP/2/TCP e HTTP/3/UDP, variar algoritmos de controle de congestionamento TCP continua sendo metodologicamente relevante. Essa variação permite observar efeitos indiretos sobre competição por CPU, cache, buffers, filas, Docker bridge, IRQs/softirqs e coexistência de tráfego no mesmo host. O QUICompare deve, portanto, registrar a configuração TCP CC mesmo quando a rodada principal usa HTTP/3/QUIC, deixando claro que a hipótese experimental pode envolver impacto sistêmico do host, e não apenas a semântica pura do protocolo de aplicação.

A limitação metodológica central é que **não faz sentido comparar HTTP/2 usando uma ferramenta de carga e HTTP/3 usando outra ferramenta com comportamento muito diferente**, pois o gerador de estresse passa a ser uma variável de confusão. O QUICompare v4.7.3 estabiliza essa comparação com `curl`, `curl-http3` e `ffmpeg`, mantendo o mesmo arquivo `.mkv`, o mesmo padrão de consumo multimídia e a mesma estrutura de captura passiva.

![Quadro metodológico curl + ffmpeg](assets/quadro_curl_ffmpeg.png)

---

## 2. Referência metodológica: RFC 2544, RFC 6815 e limites de interpretação

O QUICompare dialoga com a tradição de benchmarking descrita na **RFC 2544**, que define uma metodologia para caracterizar dispositivos de interconexão de redes por meio de testes como vazão, latência, perda de quadros e comportamento em rajadas. Entretanto, o QUICompare não se limita a reproduzir a RFC 2544: ele a usa como **referência de disciplina experimental**, acrescentando coleta ativa/passiva, tráfego de aplicação realista, análise de séries temporais e métricas fractais.

A **RFC 6815** é igualmente importante porque esclarece que os métodos derivados da RFC 2544 devem ser usados em **ambientes isolados de teste**. Como esses métodos podem sobrecarregar recursos de rede, eles não devem ser aplicados diretamente em redes de produção. Por isso, o tutorial assume duas VMs em laboratório, tráfego controlado, interface virtual conhecida e DUT isolado. Em outras palavras, o QUICompare deve ser usado para pesquisa, ensino, prototipagem e avaliação controlada de infraestrutura, não para disparar carga agressiva em redes compartilhadas sem autorização.

No QUICompare, a advertência `--allow-non-rfc2544-duration` permite rodadas curtas de depuração, como 30 s, mas a interpretação científica deve seguir uma disciplina mais robusta: durações maiores, repetição de ensaios, número adequado de clientes, controle do hipervisor e documentação do ambiente experimental. Rodadas curtas servem para validar DNS, porta, QUIC, PCAP e exportação; elas não devem ser tratadas como evidência final de desempenho.

| Referência | Papel no QUICompare | Implicação prática |
|---|---|---|
| RFC 2544 | Inspira a disciplina de benchmark, relatório e repetibilidade | Preferir medições controladas, duração suficiente, DUT isolado e variáveis bem documentadas |
| RFC 6815 | Reforça que benchmarking baseado em sobrecarga é nocivo em produção | Usar laboratório/ITE, autorização explícita e escopo experimental delimitado |
| QUICompare v4.7.3 | Estende a prática para HTTP/2, HTTP/3/QUIC, PCAP, CPU, latência, vazão e fractais | Produzir matriz de decisão para DEA, MCDM/MCDA, ML, IA e análises híbridas |


## 3. Evolução HTTP/2, HTTP/3 e QUIC

HTTP/2 opera sobre TCP e sofre com bloqueio de linha em caso de perda no transporte. HTTP/3 usa QUIC sobre UDP e move para a camada QUIC mecanismos como multiplexação de streams, negociação TLS 1.3, controle de congestionamento e recuperação de perdas. Essa diferença justifica registrar explicitamente a camada L4 em cada medição.


> Observação técnica: HTTP/3 não roda sobre TCP. Quando um servidor NGINX publica `TCP/8443`, isso representa HTTPS/HTTP/2 ou fallback TLS na mesma porta, enquanto HTTP/3/QUIC usa `UDP/8443`. Por isso o QUICompare v4.7.3 reporta `l4_protocol: TCP` ou `l4_protocol: UDP`.

### Head-of-line blocking (HoL) e a contribuição do QUIC

Em HTTP/2, vários streams podem compartilhar uma única conexão TCP. A aplicação enxerga a multiplexação, mas o transporte com o TCP continua entregando bytes em ordem. Quando um segmento TCP é perdido, dados posteriores já recebidos podem ficar bloqueados até a retransmissão do segmento faltante. Esse fenômeno é o **head-of-line blocking (HoL) no transporte**: uma perda em baixo nível pode atrasar streams independentes na camada de aplicação.

![Multiplexação HTTP/2 versus QUIC](assets/quic_multiplex.png)

O QUIC reduz esse problema ao transportar streams independentes sobre UDP, com controle de fluxo, confiabilidade, criptografia e recuperação de perdas implementados na própria camada QUIC. Assim, uma perda que afeta um stream não precisa bloquear a entrega de dados já disponíveis em outros streams. Essa é uma das razões pelas quais o QUICompare diferencia explicitamente `l4_protocol: TCP` e `l4_protocol: UDP`, especialmente ao comparar HTTP/2 e HTTP/3 em streaming de áudio/vídeo e páginas web com múltiplos objetos.

![Pilha HTTP/2 versus HTTP/3/QUIC](assets/http2_quic_stack.png)

---

## 4. Arquitetura experimental com duas VMs

O cenário-base usa duas VMs:

1. **VM QUICompare**, cliente, responsável pela geração ativa de carga com `curl`, `curl-http3` e `ffmpeg`.
2. **VM Ubuntu26s**, Device Under Test (DUT), responsável por executar DNS, servidores web e captura passiva na interface virtual.

Credenciais de laboratório:

| VM | Papel | Usuário | Senha |
|---|---|---:|---:|
| QUICompare | cliente ativo | `quicompare` | `654123` |
| Ubuntu26s | DUT/servidor | `ads` | `654123` |

> Use essas credenciais somente em ambiente de laboratório. Em ambiente público ou de produção, troque senhas, restrinja SSH e revise firewall.

> Nota sobre endereçamento: os IPs mostrados nos comandos são **hipotéticos**. Substitua `<DUT_IP>` pelo endereço atual da interface virtual da VM Ubuntu26s/DUT e ajuste o domínio `nginx.ads-cz.br` conforme o seu BIND9 ou `/etc/hosts`.

Links para download das VMs em OVA:

- [Baixar VM QUICompare em OVA](https://abre.ai/pkV9)
- [Baixar VM Ubuntu26s/DUT em OVA](https://abre.ai/pkWb)

![Cenário experimental com duas VMs](assets/scenario_two_vms_quicompare.png)

---

## 5. Serviços esperados na VM Ubuntu26s/DUT

A VM Ubuntu26s deve ser executada como Guest em hipervisor tipo I ou tipo II e deve conter:

- **BIND9**, resolvendo nomes como `nginx.ads-cz.br` para o IP do DUT;
- **Docker** com três perfis/contêineres distintos:
  1. Apache2 HTTPS/HTTP/2 publicado em `TCP/443`;
  2. NGINX HTTPS/HTTP/2 publicado em `TCP/443` e opcionalmente `TCP/8443`;
  3. NGINX HTTP/3/QUIC publicado em `UDP/8443`, com TLS/fallback em `TCP/8443` quando configurado;
- `tcpdump` e, opcionalmente, `tshark` para captura passiva na interface do DUT, usualmente `enp0s8`;
- arquivo multimídia comum, por exemplo `/var/www/html/video.mkv`.

Verificação rápida no DUT:

```bash
ifconfig
ip -br addr
ip route
ss -lntup | grep -E ':443|:8443'
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}'
```

Resultado típico esperado:

```text
TCP 443   → Apache2 ou NGINX HTTP/2
TCP 8443  → NGINX TLS/fallback quando configurado
UDP 8443  → NGINX QUIC/HTTP3
```

---

## 6. Instalação da versão estável v4.7.3

Na VM QUICompare, defina primeiro o IP atual do DUT:

```bash
export DUT_IP="<DUT_IP>"
export DUT_IFACE="enp0s8"
export DUT_USER="root"
```

```

Na primeira instalação, `ssh-copy-id` pode pedir a senha do `root` do DUT uma única vez. Depois disso, o QUICompare usa chave SSH e não precisa pedir senha durante os experimentos.

Verifique:

```bash
ssh -o BatchMode=yes -i ~/.ssh/id_ed25519 root@"$DUT_IP" "echo SSH_OK"
```

---

## 7. Validações antes das medições

### 6.1 Resolver DNS

```bash
getent hosts nginx.ads-cz.br
dig nginx.ads-cz.br
```

Se o DNS falhar, use uma das opções temporárias:

```bash
echo "${DUT_IP} nginx.ads-cz.br" | sudo tee -a /etc/hosts
```
ou edite na VM QUICompare o cliente DNS com o comando: pico /etc/resolv.conf
acrescente a linha abaixo e salve o arquivo com CTRL+X+S+enter
nameserver IP_DO_DUT

ou force resolução no curl:

```bash
curl -k --resolve nginx.ads-cz.br:443:${DUT_IP} https://nginx.ads-cz.br/video.mkv -I
```

### 6.2 Validar HTTP/2

```bash
timeout 10 curl -k --http2 -o /dev/null -w \
'http_version=%{http_version}\nhttp_code=%{http_code}\nsize_download=%{size_download}\ntime_total=%{time_total}\n' \
https://nginx.ads-cz.br/video.mkv
```

Esperado:

```text
http_version=2
http_code=200
```

Se retornar `http_version=1.1`, revise ALPN, `listen ... ssl http2`, certificados e bloco `server_name` do NGINX/Apache2.

### 6.3 Validar HTTP/3

```bash
timeout 10 /opt/curl-http3/curl/bin/curl -k --http3-only -o /dev/null -w \
'http_version=%{http_version}\nhttp_code=%{http_code}\nsize_download=%{size_download}\ntime_total=%{time_total}\n' \
https://nginx.ads-cz.br:8443/video.mkv
```

Esperado:

```text
http_version=3
http_code=200
```

Se HTTP/3 falhar, confirme `UDP/8443`, firewall, Docker publish, `reuseport`, `quic` e certificados.

---

## 8. Por que usar curl-http3 + ffmpeg?

O QUICompare v4.7.3 suporta um arranjo metodológico em que `curl`/`curl-http3` faz a sessão HTTP/2 ou HTTP/3 e `ffmpeg` consome o fluxo multimídia, aproximando o experimento de streaming realista. Isso evita comparar:

- HTTP/2 gerado por `ffmpeg` puro ou ApacheBench;
- HTTP/3 gerado por `h3load`, `quiche` ou outra ferramenta com semântica de carga diferente.

Com `curl-http3 | ffmpeg`, mantemos:

| Camada | HTTP/2 | HTTP/3 |
|---|---:|---:|
| Cliente de transporte | curl | curl-http3 |
| Consumo multimídia | ffmpeg | ffmpeg |
| Arquivo testado | mesmo `.mkv` | mesmo `.mkv` |
| Decodificação | sim | sim |
| Série temporal por PCAP | sim | sim |
| Comparabilidade experimental | alta | alta |

---

## 9. Superlight: criar dataset medição por medição

O modo `superlight` é recomendado para começar um dataset de forma controlada. Cada execução gera diretórios com `meta`, `series`, `pcap` e sumários exportáveis.

### 8.1 HTTP/2 com NGINX — sem métricas de CPU do host

```bash
quicompare --superlight \
  --ssh-auth key \
  --ssh-key ~/.ssh/id_ed25519 \
  --traffic-mode curl \
  --http-version h2 \
  --url https://nginx.ads-cz.br/video.mkv \
  --curl-insecure \
  --dut-host "$DUT_IP" \
  --dut-user root \
  --dut-iface enp0s8 \
  --duration 30 \
  --clients 10 \
  --sample-rate 10 \
  --unit bps \
  --allow-non-rfc2544-duration
```

### 8.2 HTTP/3/QUIC com NGINX — com PCAP remoto

```bash
quicompare --superlight \
  --ssh-auth key \
  --ssh-key ~/.ssh/id_ed25519 \
  --traffic-mode curl-ffmpeg \
  --http-version h3 \
  --url https://nginx.ads-cz.br:8443/video.mkv \
  --curl-bin /opt/curl-http3/curl/bin/curl \
  --curl-insecure \
  --dut-host "$DUT_IP" \
  --dut-user root \
  --dut-iface enp0s8 \
  --duration 30 \
  --clients 10 \
  --sample-rate 10 \
  --unit bps \
  --allow-non-rfc2544-duration
```

A v4.7.3 infere a porta pela URL. Logo, `https://host:8443/...` captura `8443`; `https://host/...` captura `443`.

### 8.3 HTTP/2 com métricas de CPU do host

Use em hipervisores tipo I, especialmente Proxmox, XCP-ng, ESXi ou OpenStack, quando o DUT representar um servidor virtualizado real.

```bash
quicompare --superlight \
  --ssh-auth key \
  --ssh-key ~/.ssh/id_ed25519 \
  --traffic-mode curl \
  --http-version h2 \
  --url https://nginx.ads-cz.br/video.mkv \
  --curl-insecure \
  --dut-host "$DUT_IP" \
  --dut-user root \
  --dut-iface enp0s8 \
  --host-metrics-host "$DUT_IP" \
  --host-metrics-user root \
  --measure-host-resources \
  --duration 30 \
  --clients 10 \
  --sample-rate 10 \
  --unit bps \
  --allow-non-rfc2544-duration
```

### 8.4 Apache2 HTTP/2

```bash
quicompare --superlight \
  --ssh-auth key \
  --ssh-key ~/.ssh/id_ed25519 \
  --traffic-mode curl \
  --http-version h2 \
  --url https://apache.ads-cz.br/video.mkv \
  --curl-insecure \
  --dut-host "$DUT_IP" \
  --dut-user root \
  --dut-iface enp0s8 \
  --duration 30 \
  --clients 10 \
  --sample-rate 10 \
  --unit bps \
  --allow-non-rfc2544-duration
```

---

## 10. Auto-research curto com 4 TCP CCs

Use HTTP/2 para avaliar algoritmos de controle de congestionamento TCP. HTTP/3 usa UDP/QUIC e não mede os CCs TCP do kernel da mesma maneira.

```bash
quicompare --auto-research \
  --ssh-auth key \
  --ssh-key ~/.ssh/id_ed25519 \
  --modes superlight \
  --algorithms reno cubic bbr vegas \
  --services 'nginx-h2-curl|443|https://nginx.ads-cz.br/video.mkv|nginx-https-quic||h2|curl' \
  --traffic-mode curl \
  --http-version h2 \
  --curl-insecure \
  --dut-host "$DUT_IP" \
  --dut-user root \
  --dut-iface enp0s8 \
  --duration 30 \
  --clients 10 \
  --sample-rate 10 \
  --unit bps \
  --settle-seconds 2 \
  --skip-unavailable-algorithms \
  --allow-non-rfc2544-duration
```

---

## 11. Modos mono-full e multi-full

Após validar o `superlight`, use os modos full para gerar saídas mais ricas, incluindo gráficos e métricas multifractais quando aplicável.

### 10.1 Mono-full HTTP/2

```bash
quicompare --mono-full \
  --ssh-auth key \
  --ssh-key ~/.ssh/id_ed25519 \
  --traffic-mode curl \
  --http-version h2 \
  --url https://nginx.ads-cz.br/video.mkv \
  --curl-insecure \
  --dut-host "$DUT_IP" \
  --dut-user root \
  --dut-iface enp0s8 \
  --duration 120 \
  --clients 10 \
  --sample-rate 100 \
  --unit bps
```

### 10.2 Multi-full HTTP/3

```bash
quicompare --multi-full \
  --ssh-auth key \
  --ssh-key ~/.ssh/id_ed25519 \
  --traffic-mode curl-ffmpeg \
  --http-version h3 \
  --url https://nginx.ads-cz.br:8443/video.mkv \
  --curl-bin /opt/curl-http3/curl/bin/curl \
  --curl-insecure \
  --dut-host "$DUT_IP" \
  --dut-user root \
  --dut-iface enp0s8 \
  --duration 120 \
  --clients 10 \
  --sample-rate 100 \
  --unit bps
```

Para publicação, prefira `duration >= 120`, `clients >= 10` e ensaios repetidos.

---

## 12. Interpretação de alpha-tail em medições curtas

A v4.7.3 emite o alerta:

```text
WARNING: alpha-tail classification was computed from a short-duration run.
For publication-grade interpretation, prefer >=120 s, >=10 clients, and repeated trials.
Short runs with few clients may underestimate tail behavior or over-stabilize the flow classification.
```

Campos exportados:

```text
alpha_tail_warning
alpha_tail_reliability
recommended_min_duration_seconds
recommended_min_clients
recommended_repeated_trials
```

Use execuções de 30s apenas como smoke test, validação de ambiente ou depuração de pipeline.

---

## 13. Análise exploratória após as medições

Localize saídas recentes:

```bash
find . -type f \( -iname "*summary*.txt" -o -iname "*summary*.json" -o -iname "*matrix*.csv" -o -iname "*throughput*.csv" \) \
  -printf "%T@ %p\n" | sort -nr | head -50
```

Valide campos decisórios:

```bash
grep -Rni "total_transferred_bytes\|total_transferred_mb\|l4_protocol\|http_version\|alpha_tail_warning" \
  quicompare-mpeg-* quicompare-auto-research-* 2>/dev/null | tail -160
```

A matriz final pode alimentar:

- DEA — Data Envelopment Analysis;
- MCDM/MCDA — AHP, TOPSIS, PROMETHEE, ELECTRE, VIKOR;
- regressão e modelos estatísticos;
- Machine Learning supervisionado e não supervisionado;
- IA híbrida combinando eficiência, estabilidade fractal, latência e consumo energético.

Variáveis típicas de decisão:

| Grupo | Variáveis |
|---|---|
| Identificação | `service`, `http_version`, `l4_protocol`, `tcp_congestion_control`, `clients`, `duration_seconds` |
| Desempenho | `avg_throughput`, `total_transferred_bytes`, `total_transferred_mb`, `effective_samples` |
| Latência | `avg_latency_ms`, `jitter_ms`, `packet_loss_percent` |
| Fractais | `hurst_rs`, `fractal_dimension_madogram`, `alpha_tail_shape`, `flow_classification` |
| Recursos | `avg_host_cpu_load_percent`, `max_host_cpu_load_percent`, `avg_cpu_mhz`, `avg_host_cpu_temp_c` |
| Confiabilidade | `alpha_tail_reliability`, `packet_loss_available`, `recommended_repeated_trials` |

---

## 14. Problemas comuns

### DNS resolve, mas aponta para IP errado

```bash
getent hosts nginx.ads-cz.br
sudo systemctl status bind9
sudo journalctl -u bind9 -n 80 --no-pager
```

### HTTP/2 cai para HTTP/1.1

Revise ALPN e configuração do servidor:

```bash
curl -k --http2 -I https://nginx.ads-cz.br/video.mkv
```

### HTTP/3 não responde

```bash
ssh root@"$DUT_IP" "ss -lntup | grep 8443"
ssh root@"$DUT_IP" "timeout 8 tcpdump -ni enp0s8 udp port 8443 -c 20"
```

### PCAP vazio

Verifique porta e interface:

```bash
ip -br addr
ip route
ss -lntup | grep -E ':443|:8443'
```

### `/tmp` cheio no DUT

```bash
df -h /tmp
du -hxd1 /tmp | sort -h
sudo rm -rf /tmp/*
```

---

## 15. Fechamento

O QUICompare transforma benchmarking de redes em um processo reprodutível, comparável e orientado a decisão. Sua contribuição central é unir geração ativa de tráfego multimídia, captura passiva no DUT, métricas L3/L4, séries temporais, análise fractal e matriz final para métodos quantitativos de escolha.


## Referências normativas e técnicas essenciais

- RFC 2544 — *Benchmarking Methodology for Network Interconnect Devices*.
- RFC 6815 — *Applicability Statement for RFC 2544: Use on Production Networks Considered Harmful*.
- RFC 9000 — *QUIC: A UDP-Based Multiplexed and Secure Transport*.
- RFC 9114 — *HTTP/3*.

TUTORIAL_QUICompare_v4.7.3.md
Exibindo TUTORIAL_QUICompare_v4.7.3.md…
