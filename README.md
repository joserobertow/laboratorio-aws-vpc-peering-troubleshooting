# Laboratório AWS — Troubleshooting de Conectividade em VPC Peering

Projeto de aprendizado prático sobre **redes na AWS** e **diagnóstico de conectividade** entre VPCs. O laboratório parte de uma conexão de **VPC Peering** já criada, mas com erros de configuração, e conduz a investigação até que o tráfego HTTP entre um cliente e um servidor passe a funcionar. O foco é entender rotas, security groups, network ACLs e usar o **Reachability Analyzer** para localizar o ponto de bloqueio.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ID de conta, IP real ou ARN é publicado aqui.

## Objetivos

- Reproduzir uma falha de conectividade HTTP entre duas VPCs pareadas.
- Verificar o status e a configuração da conexão de VPC Peering.
- Inspecionar tabelas de rotas das sub-redes dos dois lados.
- Revisar security groups e network ACLs para tráfego TCP 80 e retorno.
- Usar o Reachability Analyzer para identificar o componente que bloqueia o caminho.
- Corrigir a configuração e validar a resposta HTTP 200.
- Consolidar um checklist reutilizável de troubleshooting de VPC.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **VPC Peering** | Conexão privada entre duas VPCs, sem passar pela internet |
| **CIDR** | Faixas de endereços das VPCs e das sub-redes |
| **Tabela de rotas** | Rota para o CIDR da VPC par apontando para a conexão de peering |
| **Security group** | Liberação de TCP 80 na entrada do servidor e na saída do cliente |
| **Network ACL** | Regras stateless de entrada e saída, incluindo portas efêmeras de retorno |
| **Associação de sub-rede** | Garantia de que a sub-rede usa a tabela de rotas correta |
| **Reachability Analyzer** | Análise do caminho e identificação do componente que bloqueia o tráfego |
| **VPC Flow Logs** | Recurso útil para observar aceitação e rejeição de tráfego |

## Cenário

Uma empresa possui duas VPCs na mesma conta e na mesma região: uma com o **cliente HTTP** e outra com o **servidor HTTP**. O peering entre elas já existe, mas a comunicação não funciona. Um profissional júnior configurou a solução e o teste inicial falha com *Connection timed out*.

A tarefa é atuar como parte da equipe de nuvem: confirmar o sintoma, revisar cada camada do caminho, corrigir somente o que estiver errado e comprovar que o cliente consegue baixar a página do servidor.

Neste repositório, os exemplos usam faixas fictícias:

- **VPC do cliente:** `10.1.0.0/16`
- **VPC do servidor:** `10.2.0.0/16`
- **Servidor HTTP:** `<IP-PRIVADO-DO-SERVIDOR>` na porta TCP 80

## Arquitetura

![Arquitetura do laboratório de VPC Peering com troubleshooting](images/arquitetura-vpc-peering-troubleshooting.svg)

Fluxo resumido:

- O **cliente HTTP** envia uma requisição para o IP privado do servidor.
- A **tabela de rotas** da sub-rede do cliente precisa encaminhar o CIDR do servidor para a conexão de peering.
- A **conexão de peering** precisa estar ativa e pertencer à mesma conta e região do laboratório.
- A **tabela de rotas** da sub-rede do servidor precisa ter o caminho de volta para o CIDR do cliente.
- Os **security groups** e as **network ACLs** dos dois lados precisam permitir TCP 80 e o tráfego de retorno.
- O **Reachability Analyzer** percorre essa configuração e mostra onde o caminho é interrompido.

## Pré-requisitos

- Conta AWS com permissões para VPC, EC2 e Reachability Analyzer.
- Duas VPCs com CIDRs que não se sobrepõem e uma conexão de peering já criada.
- Instância de cliente HTTP com acesso pelo terminal (Session Manager ou terminal do laboratório).
- Instância de servidor HTTP com o serviço `httpd` ativo na porta 80.
- Conhecimentos básicos de Amazon VPC, Amazon EC2 e comandos Linux.

> O serviço HTTP do servidor já está em execução. O problema está na configuração de rede, não na aplicação.

## Passo a passo (resumo da prática)

### 1) Confirmar o sintoma

No terminal do cliente HTTP, executar:

```bash
wget http://<IP-PRIVADO-DO-SERVIDOR>
```

Saída esperada antes da correção:

```text
Connecting to <IP-PRIVADO-DO-SERVIDOR>:80... failed: Connection timed out.
Retrying.
```

Após algumas tentativas, interromper com `Ctrl+C`. O timeout confirma que o caminho HTTP não está completo.

### 2) Verificar a conexão de peering

1. Abrir **VPC** → **Peering connections**.
2. Confirmar:
   - status **Active**;
   - mesmo proprietário e mesma região do laboratório;
   - CIDRs das duas VPCs sem sobreposição.
3. Abrir os detalhes e revisar as VPCs de origem e destino.

Uma conexão em estado `pending-acceptance`, `rejected` ou `expired` já explica a falha. Nesse caso, aceitar ou recriar a conexão antes de seguir.

### 3) Revisar as tabelas de rotas dos dois lados

Para cada sub-rede envolvida, abrir **Route tables** e verificar a rota para o CIDR da VPC par:

| VPC | Destino | Target esperado |
|---|---|---|
| Cliente | `10.2.0.0/16` | `pcx-xxxxxxxx` |
| Servidor | `10.1.0.0/16` | `pcx-xxxxxxxx` |

Também confirmar em **Subnet associations** que a sub-rede correta está associada à tabela de rotas editada.

Erros comuns:

- rota presente apenas em um dos lados;
- destino apontando para internet gateway, NAT gateway ou outra VPC;
- tabela de rotas editada, mas não associada à sub-rede da instância.

### 4) Verificar os security groups

No **security group do servidor**, a entrada deve permitir TCP 80 vindo do CIDR do cliente (ou do security group do cliente, quando a referência entre VPCs for suportada na mesma região):

| Direção | Protocolo | Porta | Origem/destino |
|---|---|---|---|
| Entrada no servidor | TCP | 80 | `10.1.0.0/16` ou SG do cliente |
| Saída do cliente | TCP | 80 | `10.2.0.0/16` ou SG do servidor |

Security groups são stateful: a resposta é liberada automaticamente quando a conexão é permitida. Ainda assim, vale conferir se uma regra de saída restritiva no cliente não está bloqueando a requisição.

### 5) Verificar as network ACLs

As NACLs são stateless, portanto exigem regras explícitas para a ida e para o retorno. Nas sub-redes das duas VPCs, conferir:

| Local | Direção | Protocolo/porta | Observação |
|---|---|---|---|
| Sub-rede do servidor | Entrada | TCP 80 | requisição do cliente |
| Sub-rede do servidor | Saída | TCP 1024–65535 | portas efêmeras de retorno |
| Sub-rede do cliente | Saída | TCP 80 | requisição ao servidor |
| Sub-rede do cliente | Entrada | TCP 1024–65535 | portas efêmeras de retorno |

Avaliar a ordem das regras: a primeira regra que corresponde ao tráfego é aplicada, e regras com número menor têm prioridade. Uma regra de negação ampla pode bloquear o retorno mesmo que a entrada esteja liberada.

### 6) Usar o Reachability Analyzer

1. Abrir **EC2** → **Network Insights** → **Reachability Analyzer**.
2. Criar uma análise de caminho.
3. Configurar:
   - **Source type:** instance (ENI do cliente HTTP);
   - **Destination type:** instance (ENI do servidor HTTP);
   - **Protocol:** TCP;
   - **Destination port:** 80.
4. Executar a análise.

O resultado mostra se o caminho está acessível e, quando não estiver, aponta o componente que bloqueia o tráfego, como tabela de rotas, security group, NACL ou conexão de peering. O analisador avalia a configuração da rede; ele não substitui a verificação do serviço nem de firewalls do sistema operacional.

### 7) Corrigir e validar

Aplicar as correções indicadas pelo diagnóstico e repetir a análise até o caminho ficar acessível. Depois, voltar ao terminal do cliente e executar novamente:

```bash
wget http://<IP-PRIVADO-DO-SERVIDOR>
```

Saída esperada após a correção:

```text
Connecting to <IP-PRIVADO-DO-SERVIDOR>:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 51 [text/html]
Saving to: 'index.html'

'index.html' saved [51/51]
```

A resposta `200 OK` confirma que o tráfego HTTP está passando pelo peering de VPC.

## Checklist de diagnóstico

| Verificação | Onde conferir | Resultado esperado |
|---|---|---|
| Peering ativo | VPC → Peering connections | Status `Active` |
| Rota no cliente | Route table da sub-rede do cliente | CIDR do servidor via `pcx` |
| Rota no servidor | Route table da sub-rede do servidor | CIDR do cliente via `pcx` |
| Associação de sub-rede | Route table → Subnet associations | Sub-rede correta associada |
| Security group do servidor | Inbound rules | TCP 80 do CIDR/SG do cliente |
| Security group do cliente | Outbound rules | TCP 80 para o CIDR/SG do servidor |
| NACL do servidor | Inbound/Outbound | TCP 80 e portas efêmeras |
| NACL do cliente | Outbound/Inbound | TCP 80 e portas efêmeras |
| Aplicação | Instância do servidor | `httpd` ativo na porta 80 |
| Caminho | Reachability Analyzer | Caminho acessível |

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Teste inicial | `wget` termina em *Connection timed out* |
| Diagnóstico | Pelo menos uma camada de rede configurada incorretamente |
| Reachability Analyzer | Identifica o componente que bloqueia o caminho |
| Após a correção | `wget` retorna `200 OK` e salva `index.html` |
| Repetição do teste | Conexão estável entre cliente e servidor |

## Boas práticas

- Planejar CIDRs sem sobreposição antes de criar qualquer peering.
- Documentar as rotas exigidas nos dois sentidos, não apenas em um lado.
- Aplicar permissão mínima em security groups e preferir referências a security groups quando suportado.
- Lembrar que NACLs são stateless: liberar também as portas efêmeras de retorno.
- Validar a associação das sub-redes às tabelas de rotas após qualquer alteração.
- Usar o Reachability Analyzer antes e depois das mudanças para comparar o caminho.
- Habilitar VPC Flow Logs em ambientes críticos para investigar rejeições.
- Evitar regras amplas como `0.0.0.0/0` em portas administrativas.
- Registrar as alterações e manter tags nos recursos de rede.

## Limpeza / encerramento

- Encerrar o ambiente de laboratório ao final da prática.
- Em uma conta própria, remover análises do Reachability Analyzer, instâncias de teste, security groups, NACLs e a conexão de peering criados exclusivamente para o exercício.
- Não excluir recursos compartilhados do ambiente de treinamento.
- Revisar VPC Flow Logs e outros recursos de observabilidade associados.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-vpc-peering-troubleshooting.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referência conceitual consultada: documentação oficial do Amazon VPC e do Reachability Analyzer (AWS), disponível em https://docs.aws.amazon.com/vpc/.

---

**Data da atividade:** 15 de outubro de 2026.
