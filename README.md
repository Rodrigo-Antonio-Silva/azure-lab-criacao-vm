
# 💻 Laboratório Azure – Criação Rápida de Máquina Virtual (VM)

Repositório do **Desafio 2** do Bootcamp **Microsoft Azure Essentials (DIO)**.  
Laboratório: criação rápida de uma **VM Windows** pelo **Portal do Azure**, seguindo a documentação oficial.

> Guia usado: https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal?source=docs

---

## 📌 Objetivo
Criar, configurar e acessar uma **Máquina Virtual Windows** no Azure e validar o acesso remoto (RDP) e o serviço IIS.

---

## 🚀 Passo a passo (com prints)

### 1) Iniciar a criação da VM no portal
- Portal: https://portal.azure.com → **Criar um recurso** → **Máquina Virtual**.
- Defina **Nome da VM**, **Região**, **Imagem** (*Windows Server 2022 Datacenter*) e **Arquitetura (x64)**.

![Formulário de criação](./imagens/passo1-criacao-form.png)

---

### 2) Revisar as configurações
- Confirme região, tipo de segurança, imagem e tamanho (ex.: **Standard D2s v3 – 2 vCPUs / 8 GiB**).
- Clique em **Revisar + criar** e depois **Criar**.

![Resumo da VM](./imagens/passo2-resumo-vm.png)

---

### 3) Conectar via RDP
- No recurso da VM: **Conectar** → **RDP** → Baixe o arquivo `.rdp`.
- Abra o arquivo e entre com usuário/senha definidos na criação.

![Arquivo RDP salvo](./imagens/passo3-arquivo-rdp.png)

---

### 4) Validar com IIS
- No Windows da VM, habilite o **IIS** (ou use uma imagem/guia que já oriente isso).
- No seu navegador local, acesse o **IP público** da VM para ver a página padrão do IIS.

![Página padrão do IIS](./imagens/passo4-iis.png)

---

## ✅ Resultado
- VM Windows criada no Azure.
- Conexão **RDP** funcionando.
- **IIS** respondendo via IP público.

---

## 📚 Referências
- Documentação oficial do laboratório: https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal?source=docs
- DIO – Bootcamp Microsoft Azure Essentials: https://www.dio.me

---

### Autor
**Rodrigo Antônio** – Desafio 2 / AZ-900
