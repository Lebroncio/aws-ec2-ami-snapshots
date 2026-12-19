# Roteiro da prática: AMIs e Snapshots EBS

Checklist que segui no console da AWS. Região usada: **us-east-1 (Norte da Virgínia)**.

> ⚠️ Instâncias, AMIs, snapshots e volumes continuam cobrando até serem apagados. Faça a limpeza (passo 8) no mesmo dia.

## 1. Preparar a conta
- [x] Alerta no AWS Budgets de **US$ 1,00** com aviso por e-mail.
- [x] Trabalhar sempre na mesma região.
- [ ] Recomendado: MFA no usuário root e um usuário IAM para o dia a dia.

## 2. Criar a instância base
- [x] AMI **Amazon Linux 2023**, tipo **t3.micro** (nível gratuito).
- [x] Par de chaves: **Prosseguir sem par de chaves** (o acesso é pelo EC2 Instance Connect).
- [x] Security group com **SSH apenas de `18.206.107.24/29`**, o bloco de IPs do EC2 Instance Connect em us-east-1. Não usar o padrão `0.0.0.0/0`.
- [x] HTTP e HTTPS **fechados** para a internet.
- [x] Armazenamento: 8 GiB gp3 com **Criptografado = Sim**, chave KMS `aws/ebs`.
- [x] Tag `Name = lab-ec2-base`.

## 3. Personalizar a instância
Conectar pelo **EC2 Instance Connect** e rodar:

```bash
sudo dnf install -y httpd
echo "Servidor criado a partir da minha AMI" | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd
```

Conferir:

```bash
hostname
systemctl is-active httpd    # active
systemctl is-enabled httpd   # enabled
curl -s localhost            # Servidor criado a partir da minha AMI
```

> O `enable` é importante: é ele que faz o Apache subir sozinho nas instâncias criadas a partir da AMI.

## 4. Criar o snapshot EBS
- [x] EC2 → Volumes → selecionar o volume raiz → **Criar snapshot**.
- [x] Nome: `lab-ec2-snapshot`.
- [x] Esperar o status **Concluído**. Conferir que está **criptografado**.

## 5. Criar a AMI
- [x] EC2 → Instâncias → selecionar `lab-ec2-base` → Ações → Imagem e modelos → **Criar imagem**.
- [x] Nome: `lab-ec2-ami-httpd`. Manter a reinicialização ligada para os dados ficarem consistentes.
- [x] Esperar o status **Disponível**. Conferir que a AMI é **privada**.

## 6. Testar a AMI
- [x] AMIs → selecionar a AMI → **Executar instância pela AMI**.
- [x] Nome `lab-ec2-from-ami`, t3.micro, sem par de chaves, security group `launch-wizard-1` (o mesmo restrito).
- [x] Conectar pelo Instance Connect e rodar os mesmos comandos de conferência do passo 3, **sem instalar nada**.
- [x] Resultado: hostname diferente, Apache `active` e `enabled`, e a mesma página.

## 7. Segurança (conferência)
- [x] Volume, snapshot e AMI criptografados.
- [x] AMI e snapshot **privados**. Snapshot público pode expor dados para qualquer conta da AWS.
- [x] IMDSv2 obrigatório (padrão no Amazon Linux 2023).

## 8. Limpeza
- [x] **Encerrar** as duas instâncias. Os volumes raiz são apagados junto (opção "Excluir no encerramento").
- [x] **Cancelar o registro da AMI**, marcando para excluir os snapshots associados.
- [x] **Excluir o snapshot** manual `lab-ec2-snapshot`.
- [x] **Excluir o security group** `launch-wizard-1` (só funciona depois que as instâncias estão encerradas).
- [x] Conferir: 0 instâncias em execução, 0 volumes, 0 snapshots, 0 AMIs.
- [x] Manter o alerta do Budgets (não tem custo).

## Extra (não feito neste lab)
- [ ] Criar um volume a partir do snapshot na mesma zona de disponibilidade, anexar e montar em uma instância.
