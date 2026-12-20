[README (2).md](https://github.com/user-attachments/files/36602681/README.2.md)
# Ransomware e Keylogger Simulados em Python

## Sobre o projeto

Neste desafio de cibersegurança, comecei a implementar uma simulação de ransomware e estudei o funcionamento de keyloggers. Como ainda estou aprendendo Python, tive dificuldade principalmente com as chaves de criptografia, os caminhos dos arquivos e a organização das funções. Consegui avançar na parte do ransomware e deixei a recuperação de arquivos e a validação completa como pontos a melhorar.

> **Uso educativo:** os testes devem ser feitos somente com arquivos fictícios e cópias de segurança, em ambiente controlado. Não utilizar dados pessoais ou capturar informações de outras pessoas.

## Tecnologias utilizadas

- Python 3
- Biblioteca `cryptography` e `Fernet`
- VS Code e terminal

## Comandos para preparar o ambiente

Os comandos abaixo servem para **reproduzir a preparação do meu experimento**. Não são uma transcrição confirmada do meu histórico do terminal.

### 1. Conferir o Python

```bash
python --version
```

### 2. Instalar a biblioteca usada no código

```bash
python -m pip install cryptography
```

### 3. Criar uma pasta isolada com arquivos fictícios

```bash
mkdir test_siles
```

No Windows, se a pasta já existir, não é necessário recriá-la. O nome `test_siles` foi o que apareceu no código inicial; antes de executar, confira se a pasta tem exatamente esse nome.

Criei arquivos de teste dentro dessa pasta, sem informações verdadeiras. **É importante manter cópias dos originais**, porque meu código inicial sobrescreve o conteúdo dos arquivos encontrados.

### 4. Executar o código de estudo

**Não execute `ransomware.py` antes de limitar e revisar o código para trabalhar apenas com cópias descartáveis.** Depois de isolar e verificar o projeto, o comando de execução do arquivo Python é:

```bash
python ransomware.py
```

Este comando é mostrado para documentar o projeto, **não como garantia de que o script esteja seguro na forma atual**. No código que desenvolvi, a rotina usa `os.walk()` para procurar arquivos, gera `chave.key` e escreve uma mensagem fictícia em `LEIA ISSO.txt`. A rotina de descriptografia ainda não foi demonstrada.

## O que consegui implementar

- Geração de uma chave Fernet.
- Leitura da chave salva em arquivo.
- Função para transformar arquivos em uma pasta indicada.
- Procura de arquivos usando `os.walk()`.
- Criação de uma mensagem fictícia de aviso.

## Keylogger: parte estudada

Também estudei os riscos de registrar teclas digitadas. Para uma demonstração segura, a alternativa é registrar apenas textos **digitados voluntariamente dentro do próprio programa**, sem monitorar o teclado do sistema nem enviar informações pela internet. Não estou afirmando que implementei uma captura oculta.

## Dificuldades e aprendizados

Minha maior dificuldade foi entender a criptografia e como os caminhos dos arquivos funcionavam. Fui dividindo o projeto em funções menores e revisando cada etapa. Aprendi que testar aos poucos e preservar arquivos originais é essencial para não perder dados. Ainda preciso concluir e conferir a rotina de recuperação e reunir capturas reais dos testes.

## Medidas de defesa

- Guardar backups separados e testar a recuperação.
- Usar antivírus e manter o sistema atualizado.
- Evitar executar arquivos desconhecidos.
- Usar senhas fortes e autenticação multifator sempre que disponível.
- Estudar ameaças apenas em ambientes autorizados.

## Próximos passos

1. Limitar de forma explícita o script a uma única pasta descartável.
2. Implementar e testar a recuperação dos arquivos fictícios.
3. Registrar capturas de tela reais, sem informações sensíveis.
4. Documentar a simulação consentida de entrada de texto.
