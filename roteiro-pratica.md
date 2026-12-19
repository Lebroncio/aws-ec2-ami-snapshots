# Roteiro da prática: AMI e Snapshots EBS

Guia para fazer a parte prática do lab no console da AWS. Use como checklist e tire prints de cada etapa para a pasta `images/`.

> ⚠️ **Custos:** instâncias, AMIs e snapshots geram cobrança enquanto existirem. Faça a etapa 9 (limpeza) no mesmo dia.

## 1. Preparação da conta
- [ ] Ativar MFA no usuário root
- [ ] Criar um usuário IAM para o dia a dia (não usar o root na prática)
- [ ] Criar um alerta de orçamento no AWS Budgets (ex.: US$ 1,00)
- [ ] Escolher uma região e usar a mesma em todo o lab

## 2. Criar a instância base
- [ ] EC2 > Launch instance
- [ ] Imagem: Amazon Linux 2023
- [ ] Tipo: um tipo elegível ao nível gratuito
- [ ] Key pair: criar ou usar um existente
- [ ] Security group: SSH liberado apenas para "My IP"
- [ ] Print: instância em estado "Running"

## 3. Personalizar a instância
Conectar pelo EC2 Instance Connect e instalar algo que prove que a AMI guarda a configuração:

```bash
sudo dnf install -y httpd
echo "Servidor criado a partir da minha AMI" | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd
```

- [ ] Print: comandos executados

## 4. Criar um Snapshot EBS
- [ ] EC2 > Volumes > selecionar o volume da instância
- [ ] Actions > Create snapshot (adicionar uma descrição e uma tag Name)
- [ ] Aguardar o status "Completed"
- [ ] Print: snapshot concluído

## 5. Criar uma AMI
- [ ] EC2 > Instances > selecionar a instância
- [ ] Actions > Image and templates > Create image
- [ ] Observação: por padrão a instância é reiniciada durante a criação da AMI
- [ ] Aguardar o status "Available" em EC2 > AMIs
- [ ] Print: AMI disponível

## 6. Lançar uma nova instância a partir da AMI
- [ ] EC2 > AMIs > selecionar a AMI > Launch instance from AMI
- [ ] Conectar e conferir que o httpd e o arquivo index.html já existem
- [ ] Print: prova de que a configuração foi preservada

## 7. Restaurar um volume a partir do snapshot
- [ ] EC2 > Snapshots > selecionar > Actions > Create volume from snapshot
- [ ] Criar o volume na mesma zona de disponibilidade da instância
- [ ] (Opcional) Anexar o volume a uma instância e montar
- [ ] Print: volume criado

## 8. Segurança
- [ ] Conferir que a AMI e o snapshot estão **privados** (nunca públicos)
- [ ] Conferir se a criptografia do EBS está ativa
- [ ] Anotar no README o que aprendeu sobre os riscos de compartilhar snapshots

## 9. Limpeza (obrigatória)
Nesta ordem:
- [ ] Encerrar (terminate) todas as instâncias criadas
- [ ] Cancelar o registro (deregister) da AMI
- [ ] Excluir os snapshots, inclusive o que a AMI criou automaticamente
- [ ] Excluir os volumes avulsos
- [ ] Conferir no Billing que não sobrou nenhum recurso
