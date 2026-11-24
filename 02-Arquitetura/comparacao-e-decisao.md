# Comparação e decisão — WaterSoft Ltda.

## Comparação 1: notebook do perfil CON

| Critério | A) Lenovo ThinkPad E14 (escolhida) | B) Dell Latitude 3450 |
|---|---|---|
| Especificação | Core Ultra 5 125U, 16 GB, 512 GB, 14” FHD | Core i5-1335U, 16 GB, 512 GB, 14” FHD |
| Preço de referência | R$ 5.500,00 | R$ 5.900,00 |
| Desempenho | Superior em eficiência e gráficos integrados | Bom, geração anterior |
| Consumo / bateria | Melhor autonomia (CPU mais eficiente) | Autonomia menor |
| Expansão | RAM até 64 GB, SSD substituível | RAM até 32 GB |
| Garantia | Garantia corporativa com extensão | Garantia corporativa com extensão |

**Decisão:** a opção A vence porque custa cerca de 7% menos, tem processador mais novo e eficiente e permite mais RAM para VMs em campo. Foi escolhida pelo conjunto de critérios técnicos e não apenas pelo menor preço.

## Comparação 2: armazenamento do SRV-01

| Critério | A) RAID 10 com 4 SSD (escolhida) | B) RAID 5 com 4 SSD |
|---|---|---|
| Capacidade útil | 3,84 TB | 5,76 TB |
| Tolerância a falhas | 1 disco por par espelhado | 1 disco no total |
| Desempenho de escrita | Alto, sem cálculo de paridade | Menor, por causa da paridade |
| Reconstrução | Rápida (cópia do espelho) | Lenta e arriscada |
| Custo por TB útil | Maior | Menor |

**Decisão:** mesmo com menos espaço útil, o RAID 10 é melhor para servidores de VMs, que fazem muita escrita e não podem ficar lentos nem arriscar perder dados durante a reconstrução. 3,84 TB cobrem as necessidades previstas com folga.
