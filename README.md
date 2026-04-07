# AWS-Cost-Optimization-Lab-EC2-RDS-Right-Sizing-for-Production-Workloads
Este laboratório prático simula um cenário real de **otimização de custos na AWS** após uma migração de banco de dados. Você atuará como uma arquiteta de soluções responsável por reduzir custos operacionais da cafeteria Café sem impactar a disponibilidade do aplicativo web.

### 🎯 Objetivos de Aprendizado

Ao final deste laboratório, você será capaz de:

- ✅ Identificar recursos ociosos ou subutilizados na AWS
- ✅ Remover componentes legados (como bancos de dados locais não utilizados)
- ✅ Redimensionar instâncias EC2 para cargas de trabalho específicas
- ✅ Estimar e comparar custos usando a AWS Price Calculator
- ✅ Aplicar princípios de FinOps para redução de gastos em nuvem

### 📊 Resultados de Negócio

| Métrica | Antes da Otimização | Depois da Otimização | Economia |
|---------|---------------------|----------------------|----------|
| **Tipo de Instância** | t3.small (2 vCPU, 2GB RAM) | t3.micro (2 vCPU, 1GB RAM) | **~50% custo/hora** |
| **Armazenamento EBS** | 40 GB gp2 | 20 GB gp2 | **50% menos** |
| **Componentes Removidos** | MariaDB Local (20GB) | - | **CPU + I/O liberados** |
| **Custo Mensal Total** | **$35.60** | **$25.18** | **💰 $10.42/mês (29.3%)** |

### 🏗️ Arquitetura da Solução

#### 🔴 Antes da Otimização (Ineficiente)

```
┌─────────────────────────────────────────┐
│           AWS Cloud                      │
│  ┌─────────────────────────────────┐    │
│  │     EC2 Instance (t3.small)      │    │
│  │  ┌─────────────────────────┐    │    │
│  │  │  Web Application (Café)  │    │    │
│  │  └─────────────────────────┘    │    │
│  │  ┌─────────────────────────┐    │    │
│  │  │  MariaDB (Local)         │    │    │
│  │  │  20GB occupied           │    │    │
│  │  └─────────────────────────┘    │    │
│  │         EBS: 40GB gp2            │    │
│  └─────────────────────────────────┘    │
│                                          │
│  ┌─────────────────────────────────┐    │
│  │   RDS Instance (db.t3.micro)     │    │
│  │   MariaDB - 20GB                 │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

#### 🟢 Depois da Otimização (Eficiente)
```
┌─────────────────────────────────────────┐
│           AWS Cloud                      │
│  ┌─────────────────────────────────┐    │
│  │   EC2 Instance (t3.micro) ✨     │    │
│  │  ┌─────────────────────────┐    │    │
│  │  │  Web Application (Café)  │    │    │
│  │  └─────────────────────────┘    │    │
│  │    (Local DB REMOVED) 🗑️        │    │
│  │         EBS: 20GB gp2            │    │
│  └─────────────────────────────────┘    │
│                                          │
│  ┌─────────────────────────────────┐    │
│  │   RDS Instance (db.t3.micro)     │    │
│  │   MariaDB - 20GB (unchanged)     │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

## 🚀 Início Rápido (5 minutos)

### Pré-requisitos

```bash
# Ferramentas necessárias
- AWS Account (ou AWS Academy Lab)
- AWS CLI instalada e configurada
- Git
- Terminal (Linux/Mac) ou PuTTY (Windows)
- Chave SSH (.pem ou .ppk)
```

### Configuração do Ambiente

```bash
# 1. Clone o repositório
git clone https://github.com/DevAmeliaViana/-AWS-Cost-Optimization-Lab-EC2-RDS-Right-Sizing-for-Production-Workloads.git
cd aws-cost-optimization-rightsizing-lab

# 2. Configure suas credenciais AWS
aws configure
# AWS Access Key ID: [sua-access-key]
# AWS Secret Access Key: [sua-secret-key]
# Default region name: us-east-1 (ou sua região)
# Default output format: json

# 3. Execute o script de validação do ambiente
./scripts/check-prerequisites.sh
```

---

## 📝 Guia Passo a Passo do Laboratório

### 🔧 Tarefa 1: Análise e Remoção de Recursos Ociosos

#### 1.1 Conectar à instância EC2 via SSH

```bash
# Para Mac/Linux
chmod 400 labsuser.pem
ssh -i labsuser.pem ec2-user@<PUBLIC-IP>

# Para Windows (PuTTY)
# Host: ec2-user@<PUBLIC-IP>
# Auth: labsuser.ppk
```

#### 1.2 Identificar banco de dados local não utilizado

```bash
# Verificar serviço MariaDB em execução
sudo systemctl status mariadb

# Verificar tamanho do banco de dados
sudo du -sh /var/lib/mysql
# Saída esperada: ~20GB ocupados
```

#### 1.3 Remover banco de dados local

```bash
# Parar o serviço
sudo systemctl stop mariadb

# Desinstalar completamente
sudo yum -y remove mariadb-server

# Remover arquivos residuais
sudo rm -rf /var/lib/mysql
sudo rm -rf /etc/my.cnf*

# Confirmar remoção
rpm -qa | grep mariadb
# Não deve retornar pacotes do servidor
```

### 🔄 Tarefa 2: Right-Sizing da Instância EC2

#### 2.1 Obter o ID da instância

```bash
# Usando AWS CLI
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=CafeInstance" \
  --query "Reservations[0].Instances[0].InstanceId" \
  --output text)

echo "Instance ID: $INSTANCE_ID"
```

#### 2.2 Parar a instância

```bash
# Parar a instância
aws ec2 stop-instances --instance-ids $INSTANCE_ID

# Aguardar parada completa
aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID

# Verificar status
aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query "Reservations[0].Instances[0].State.Name"
# Deve retornar: "stopped"
```

#### 2.3 Modificar o tipo de instância

```bash
# Alterar de t3.small para t3.micro
aws ec2 modify-instance-attribute \
  --instance-id $INSTANCE_ID \
  --instance-type "{\"Value\": \"t3.micro\"}"

# Verificar alteração
aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query "Reservations[0].Instances[0].InstanceType"
# Deve retornar: "t3.micro"
```

#### 2.4 Iniciar a instância otimizada

```bash
# Iniciar instância
aws ec2 start-instances --instance-ids $INSTANCE_ID

# Aguardar início
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

# Obter novo IP público
aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query "Reservations[0].Instances[0].PublicIpAddress" \
  --output text
```

### 💰 Tarefa 3: Estimativa de Custos com AWS Price Calculator

#### 3.1 Calcular custos ANTES da otimização

Acesse: https://calculator.aws

**Configuração EC2 (Pré-otimização):**
```yaml
Region: us-east-1
Operating System: Linux
Instance Type: t3.small
Pricing Model: On-Demand
EBS Volume: gp2, 40 GB
Usage: 730 hours/month (100%)
```

**Configuração RDS (Ambos cenários):**
```yaml
Engine: MariaDB
Instance Type: db.t3.micro
Storage: 20 GB gp2
Deployment: Single-AZ
Pricing Model: On-Demand
```

#### 3.2 Calcular custos DEPOIS da otimização

**Configuração EC2 (Pós-otimização):**
```yaml
Instance Type: t3.micro ✨
EBS Volume: gp2, 20 GB ✨
# Demais configurações inalteradas
```

#### 3.3 Comparação de custos

| Serviço | Antes (t3.small) | Depois (t3.micro) | Economia |
|---------|------------------|--------------------|----------|
| **EC2 Compute** | $15.18 | $7.59 | **$7.59** |
| **EBS Storage** | $4.00 | $2.00 | **$2.00** |
| **RDS** | $14.71 | $14.71 | $0 |
| **Total Mensal** | **$33.89** | **$24.30** | **💰 $9.59** |

> **Nota:** Os valores podem variar ligeiramente por região. Consulte a [AWS Price Calculator](https://calculator.aws) para preços atuais.

### ✅ Tarefa 4: Validação e Testes

#### 4.1 Testar aplicação web

```bash
# Obter DNS público da instância
PUBLIC_DNS=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query "Reservations[0].Instances[0].PublicDnsName" \
  --output text)

# Acessar no navegador
echo "http://$PUBLIC_DNS/cafe"
```

#### 4.2 Verificar métricas de desempenho

```bash
# Verificar uso de memória (agora 1GB disponível)
free -h

# Verificar espaço em disco (agora ~20GB total)
df -h

# Verificar processos (MariaDB não deve estar rodando)
ps aux | grep -E "(mysql|mariadb)"
```

#### 4.3 Script de validação automática

```bash
# Execute o script de verificação
./scripts/verify-optimization.sh $INSTANCE_ID
```

# Calcular economia estimada
if [ "$INSTANCE_TYPE" == "t3.micro" ]; then
  echo ""
  echo "💰 ECONOMIA ESTIMADA:"
  echo "   Antes (t3.small): ~$15.18/mês"
  echo "   Agora (t3.micro): ~$7.59/mês"
  echo "   Economia: ~$7.59/mês + $2.00/mês (EBS)"
  echo "   TOTAL: ~$9.59/mês (~29% de redução)"
else
  echo "⚠️ Instância ainda não otimizada. Tipo atual: $INSTANCE_TYPE"
fi
```

---

## 📊 Relatório de Custos (CSV)

### `docs/cost-comparison-report.csv`
```csv
Cenário,Serviço,Tipo,Configuração,Custo Mensal (USD)
Antes da Otimização,EC2 Compute,t3.small,Linux - On-Demand,15.18
Antes da Otimização,EBS Storage,gp2,40 GB,4.00
Antes da Otimização,RDS,db.t3.micro,MariaDB - 20GB - Single-AZ,14.71
Antes da Otimização,Total,,,33.89
Depois da Otimização,EC2 Compute,t3.micro,Linux - On-Demand,7.59
Depois da Otimização,EBS Storage,gp2,20 GB,2.00
Depois da Otimização,RDS,db.t3.micro,MariaDB - 20GB - Single-AZ,14.71
Depois da Otimização,Total,,,24.30
Economia Mensal,,,,"9.59 (28.3%)"
```

---

## 🎓 Lições Aprendidas e Boas Práticas

### ✅ O que funciona bem:
1. **Right-sizing regular**: Revisar tipos de instância a cada 3-6 meses
2. **Remoção de legados**: Eliminar componentes não utilizados após migrações
3. **Monitoramento contínuo**: Usar CloudWatch e Trusted Advisor
4. **Documentação**: Manter registro de todas as mudanças

### ⚠️ Cuidados a serem tomados:
1. **Testar em ambiente de staging** antes de produção
2. **Verificar dependências** entre serviços
3. **Planejar janela de manutenção** para mudanças
4. **Fazer backup** antes de modificações significativas

### 🛠️ Ferramentas recomendadas:
- **AWS Compute Optimizer**: Recomenda tipos de instância ideais
- **AWS Trusted Advisor**: Identifica recursos ociosos
- **AWS Cost Explorer**: Visualiza tendências de gastos
- **AWS Budgets**: Define alertas de custo

---

## 🔗 Recursos e Referências

### Documentação Oficial AWS
- [AWS Cost Optimization Best Practices](https://aws.amazon.com/aws-cost-management/aws-cost-optimization/)
- [EC2 Rightsizing Guidelines](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/rightsizing.html)
- [AWS Price Calculator User Guide](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is.html)
- [FinOps on AWS](https://aws.amazon.com/finops/)

### Comunidade e Learning
- [AWS Workshops: Cost Optimization](https://workshops.aws/cost-optimization/)
- [AWS Well-Architected Framework - Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)

---

## 📝 Licença

MIT License - Veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## ✨ Reconhecimentos

Este laboratório foi inspirado em cenários reais de otimização de custos em ambientes de produção AWS.

**Cafeteria Café** - Um case fictício desenvolvido para fins educacionais.

