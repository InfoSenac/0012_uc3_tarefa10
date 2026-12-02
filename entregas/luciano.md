# Laudo Técnico de Armazenamento – Hiren's BootCD PE v1.0.8

* **Técnico Responsável:** luciano martins
* **Data da Execução:** 02/12/2026
* **VM Utilizada:** `HBCD-v1.0.8`

---

## 1. Particionamento e Formatação (AOMEI / DiskGenius)

| Parâmetro Configurado | Valor Aplicado |
| :--- | :--- |
| **Disco Alvo** | Disk 1 (20 GB VDI) |
| **Tabela de Partição** | GPT |
| **Sistema de Arquivos** | NTFS |
| **Letra Atribuída** | `C:\` |

**Evidência 1 – Gerenciador de Partições:**
![Particionamento GPT NTFS]!(luciano-benchmark.png.png) (luciano-particao.png.png)

---

## 2. Análise de Saúde S.M.A.R.T. (CrystalDiskInfo)

* **O CrystalDiskInfo exibiu os atributos S.M.A.R.T. do disco de 20 GB?** não
* **Justificativa Técnica:** 
O disco analisado é um disco virtual (VDI) executado sobre o Oracle VirtualBox. Nesse tipo de ambiente, o sistema operacional convidado não possui acesso direto ao hardware físico do computador hospedeiro. Assim, os atributos S.M.A.R.T. (Self-Monitoring, Analysis and Reporting Technology), normalmente disponíveis em HDs e SSDs reais, são ocultados ou parcialmente emulados pelo hipervisor.
Por esse motivo, ferramentas como o CrystalDiskInfo geralmente não conseguem acessar informações reais de saúde do dispositivo, como temperatura, setores realocados, horas de funcionamento e demais sensores físicos. Em um equipamento real, essas informações seriam disponibilizadas diretamente pelo firmware do disco, permitindo uma avaliação mais precisa da condição do armazenamento.


---

## 3. Teste de Desempenho de Leitura (HD Tune Benchmark)

| Métrica Aferida | Resultado Obtido |
| :--- | :--- |
| **Taxa Mínima (Minimum)** | 164.6___ MB/s |
| **Taxa Máxima (Maximum)** | 400.8___ MB/s |
| **Taxa Média (Average)** | 377.4___ MB/s |
| **Tempo de Acesso (Access Time)** | _0.2__ ms |

**Evidência 2 – Gráfico do Benchmark:**
![Benchmark HD Tune]!(luciano-benchmark.png-1.png)
