Get-FileHash data\raw\esol.csv -Algorithm SHA256
# Procedência dos dados

- **Conjunto:** ESOL/Delaney, distribuído pelo MoleculeNet
- **Arquivo original:** `delaney-processed.csv`
- **Arquivo local:** `data/raw/esol.csv`
- **Data do download:** [preencher]
- **Número de linhas observado:** [preencher; esperado: 1.128 moléculas]
- **SHA-256 do arquivo local:** [preencher, opcional]
- **Alvo:** solubilidade aquosa medida em escala logarítmica (logS)

O CSV bruto fica apenas na máquina local e não é versionado, pois a
licença desta cópia não foi verificada para redistribuição. Este
arquivo registra a procedência para que o experimento possa ser
reproduzido a partir da fonte.

Se a versão baixada trouxer uma coluna de solubilidade **prevista**
pelo ESOL, ela nunca deve ser usada como variável de entrada do
modelo: isso vazaria para o treinamento uma resposta produzida por
outro modelo e inflaria artificialmente o desempenho.