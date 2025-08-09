# Qlik Files Monitor

Automação em **QLIK** para **monitorar e notificar** arquivos de dados (`.csv`, `.xlsx`, `.parquet`) utilizados em um processo ETL.  
O script **`Z002-Monitoria_Alerta-Aplicativos_Qlik-v01.02.txt`** lê os arquivos presentes em diretórios configurados, identifica carregamentos realizados no dia e exibe o resultado em tabela dentro do Qlik.

Quando um arquivo novo é detectado (ou alterado), o processo registra a ocorrência e pode, opcionalmente, disparar alertas.

> *O envio de alerta é opcional e deve ser configurado no ambiente Qlik conforme a necessidade.

---

## Principais recursos
- Monitoramento de diretórios e arquivos por extensão, dentro do Qlik.
- Detecção de criação e alteração de arquivos no dia.
- Registro em tabela para fácil consulta.
- Possibilidade de integração com canais de notificação externos.
- Simples adaptação para diferentes pastas e formatos.

---

## Pré-requisitos
- **QLIK Sense** ou **QLIKView** instalado e configurado.
- Acesso de leitura ao(s) diretório(s) que será(ão) monitorado(s).
- Permissão para configurar conexões e variáveis no Qlik.

---

## Como usar
Para executar este código, você deve **colar o conteúdo do arquivo `.txt` no editor de script de dados do Qlik** e fazer as devidas modificações conforme o seu projeto.