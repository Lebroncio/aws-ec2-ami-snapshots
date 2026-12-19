# Gerenciando Instâncias EC2 na AWS: AMIs e Snapshots EBS

Projeto do lab **"Gerenciando Instâncias EC2 na AWS"**, da Formação AWS Cloud Foundations da [DIO](https://www.dio.me/).

Fiz tudo no console da AWS, na região **us-east-1 (Norte da Virgínia)**, dentro do nível gratuito. Ao final apaguei todos os recursos.

## 🎯 Objetivo

Praticar o gerenciamento de instâncias EC2 com foco em:

- criação e uso de **AMIs (Amazon Machine Images)**;
- criação de **Snapshots EBS**;
- boas práticas de **custo e segurança**.

## 📚 Conceitos

### AMI (Amazon Machine Image)

É um "molde" de servidor. Guarda o sistema operacional, os programas instalados, as configurações e o mapeamento dos discos. Com uma AMI eu consigo subir quantas máquinas iguais eu quiser, sem precisar instalar tudo de novo. É útil para padronizar servidores, escalar e ter um ponto de recuperação da máquina inteira.

### Snapshot EBS

É uma cópia de um volume EBS (o disco da instância) em um momento específico. Fica guardado no Amazon S3, gerenciado pela própria AWS, e é incremental: depois do primeiro, só as mudanças são salvas. Serve como backup e para criar novos volumes a partir dele.

### Diferença entre AMI e Snapshot

O snapshot é o backup de **um disco**. A AMI é o pacote da **máquina inteira** (discos + configuração de boot). Por baixo, a AMI usa snapshots: quando criei a minha AMI, a AWS gerou um snapshot só para ela. Por isso, ao apagar uma AMI, é preciso apagar também o snapshot associado, senão ele continua cobrando.

## 🛠️ O que eu fiz na prática

O passo a passo completo está em [`roteiro-pratica.md`](roteiro-pratica.md).

| Recurso | Nome | Detalhe |
|---|---|---|
| Alerta de orçamento | `alerta-lab-ec2` | US$ 1,00 com aviso por e-mail |
| Instância base | `lab-ec2-base` | t3.micro, Amazon Linux 2023 |
| Security group | `launch-wizard-1` | SSH liberado só para o EC2 Instance Connect |
| Volume raiz | 8 GiB gp3 | criptografado (chave `aws/ebs`) |
| Snapshot | `lab-ec2-snapshot` | criptografado (herdou do volume) |
| AMI | `lab-ec2-ami-httpd` | privada e criptografada |
| Instância clonada | `lab-ec2-from-ami` | criada a partir da AMI |

**1. Alerta de custo primeiro.** Antes de criar qualquer coisa, configurei um orçamento de US$ 1 para receber e-mail se algo começasse a cobrar.

**2. Instância base.** Amazon Linux 2023, t3.micro, sem par de chaves (acesso pelo EC2 Instance Connect), volume criptografado e SSH restrito.

![Instâncias em execução](images/01-instancias-running.png)

**3. Personalização.** Instalei o Apache e criei uma página simples:

```bash
sudo dnf install -y httpd
echo "Servidor criado a partir da minha AMI" | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd
```

Conferi com `systemctl is-active httpd` (active), `systemctl is-enabled httpd` (enabled) e `curl localhost`.

![Apache configurado](images/02-httpd-configurado.png)

**4. Snapshot do volume raiz.** Saiu criptografado automaticamente, porque o volume já era.

![Snapshot criado](images/03-snapshot-criado.png)

**5. AMI a partir da instância.** Deixei a opção de reinicialização ligada para garantir que os dados estivessem consistentes no disco.

![AMI disponível](images/04-ami-disponivel.png)

**6. Nova instância a partir da AMI.** Sem instalar nada, a máquina nova já subiu com o Apache ativo e a mesma página. O hostname mudou, mas o "Last login" exibido era o da máquina original, o que mostra que o disco foi clonado.

![Instância criada a partir da AMI](images/05-instancia-da-ami.png)

**7. Limpeza.** Encerrei as duas instâncias (os volumes foram apagados junto), cancelei o registro da AMI excluindo o snapshot associado, apaguei o snapshot manual e o security group. No fim, a região ficou com 0 volumes, 0 snapshots e 0 AMIs.

![Limpeza concluída](images/06-limpeza-concluida.png)

## 🧩 Problemas que encontrei e como resolvi

- **A instância não foi criada na primeira tentativa.** Ao clicar em executar, apareceu um aviso pedindo par de chaves e o processo parou. Resolvi escolhendo "Prosseguir sem par de chaves", já que o acesso seria pelo EC2 Instance Connect.
- **SSH aberto para a internet inteira.** O assistente sugere `0.0.0.0/0` por padrão. Troquei pelo bloco de IPs do EC2 Instance Connect em us-east-1 (`18.206.107.24/29`), assim só o serviço da AWS consegue conectar.
- **Volume sem criptografia.** O padrão veio "não criptografado". Ativei a criptografia com a chave gerenciada `aws/ebs`, que não tem custo extra.

## 🔐 Boas práticas de custo e segurança

- **Alerta de orçamento** antes de começar.
- **Criptografia em repouso** no volume EBS. O snapshot e a AMI herdam a criptografia.
- **Menor privilégio na rede:** SSH só para o Instance Connect, HTTP e HTTPS fechados.
- **Sem chave `.pem`** para guardar ou vazar. O Instance Connect usa uma chave temporária.
- **IMDSv2 obrigatório** (padrão no Amazon Linux 2023), o que protege as credenciais da instância contra ataques do tipo SSRF.
- **AMI e snapshot privados.** Compartilhar uma AMI ou snapshot como público pode expor dados e configurações para qualquer conta da AWS.
- **Tags de nome em tudo**, o que facilitou achar e apagar os recursos.
- **Limpeza completa no final:** instância parada ainda cobra disco, e snapshot ou AMI esquecidos continuam cobrando armazenamento.

## 💡 Aprendizados

O que mais me marcou foi perceber que as configurações padrão da AWS nem sempre são as mais seguras. O SSH vinha aberto para o mundo e o disco vinha sem criptografia. Se eu só clicasse em "próximo", teria um servidor exposto. Isso reforçou para mim que segurança em nuvem começa nos detalhes da criação.

Também entendi na prática a relação entre AMI e snapshot: a AMI depende de um snapshot, e apagar uma sem a outra deixa sobra cobrando. E aprendi que o `systemctl enable` é o que faz o serviço subir sozinho nas máquinas clonadas.

Para os próximos labs vou manter o mesmo hábito: alerta de custo antes, configuração segura durante e limpeza completa depois.

## 🔗 Referências

- [Documentação da AWS: Amazon EC2 AMIs](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/AMIs.html)
- [Documentação da AWS: Snapshots do Amazon EBS](https://docs.aws.amazon.com/pt_br/ebs/latest/userguide/ebs-snapshots.html)
- [Documentação da AWS: EC2 Instance Connect](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/connect-linux-inst-eic.html)
- [DIO](https://www.dio.me/)
