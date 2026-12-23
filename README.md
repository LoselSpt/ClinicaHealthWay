# ClinicaHealthWay

Sistema de gerenciamento clínico (ERP Desktop) desenvolvido em **Java** com **Maven**, **Java Swing** e **MySQL** (`mysql-connector-j 8.3.0`), estruturado em camadas (`entidades`, `daos`, `screens`, `interfaces`, `exceptions`).

## Funcionalidades Principais

- **Autenticação e Controle de Acesso:** Login (`LoginForm`), gestão de usuários, perfis e permissões por funcionalidade (`Usuario`, `Perfil`, `EnumFuncionalidades`, `EnumStatusUsuario`).
- **Cadastros Clínicos:** Pacientes (`Pessoa`), Médicos (`Medico`), Especialidades (`Especialidade`) e Convênios (`Convenio`).
- **Agendamento e Atendimento:** Marcação e listagem de consultas (`AgendamentoForm`, `ConsultaListaForm`), atendimento médico (`AtendimentoMedicoForm`) e registro de prontuário (`ProntuarioForm`).
- **Persistência Relacional:** Camada DAO dedicada (`BaseDao` e DAOs por entidade) integrada ao MySQL via JDBC.

## Estrutura do Projeto

```text
src/main/java/br/edu/imepac/clinica/
├── ClinicaDesktop202501.java   # Ponto de entrada da aplicação
├── daos/                       # Persistência JDBC / MySQL (BaseDao, ConsultaDao, ProntuarioDao, etc.)
├── entidades/                  # Modelos de domínio e enums
├── exceptions/                 # Exceções de validação (CampoObrigatorioException)
├── interfaces/                 # Contratos (Persistente)
└── screens/                    # Interfaces gráficas Swing (Login, MainMenu, cadastros e atendimento)
```

## Tecnologias

- **Java** (Maven)
- **MySQL** (`mysql-connector-j 8.3.0`)
- **Java Swing** + `AbsoluteLayout`

## Como Executar

1. Certifique-se de ter **Java** e **Maven** instalados, além de uma instância **MySQL** configurada.
2. Compile o projeto:
   ```bash
   mvn clean package
   ```
3. Execute a classe principal `br.edu.imepac.clinica.ClinicaDesktop202501`.
