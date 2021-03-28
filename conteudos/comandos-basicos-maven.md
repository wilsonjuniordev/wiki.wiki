<h4 align="center">
  🚀 Comandos básicos do Maven
</h4>

<p align="center">
  <a href="#notebook-documentação">Documentação</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#computer-comandos">Comandos</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#memo-licença">Licença</a>
</p>
<br>

## :notebook: Documentação

- [Link da documentação do Maven](https://maven.apache.org/guides/index.html)

- [Link do repositório central do Maven](https://search.maven.org/)


## :computer: Comandos

- `mvn --version`<br>
Você deverá ver a versão do Maven instalada e
a versão do JDK. Observe que o JDK é obrigatório, assim como
a definição das variáveis de ambiente **JAVA_HOME** e **M2_HOME**.

  #### Limpar, compilar, executar testes de unidade e cobertura
- `mvn clean`<br>
Limpa todas as dependências  (.jars), remove o diretório _target_

- `mvn clean install`<br>
Boa prática adotada para gerar o pacote de deploy do projeto.

- `mvn compile`<br>
Compila o projeto, deposita resultados no diretório _target_

- `mvn test`<br>
Executa todos os testes do projeto. 

   - Para executar apenas parte dos testes, por exemplo,
aqueles contidos em uma dada classe execute `mvn -Dtest=NomeDaClasseTest test`.

   - Para executar um
único teste `mvn -Dtest=NomeDaClasseTest#nomeDoMetodo test`.

- `mvn verify -P cobertura`<br>
Executa testes de unidade e produz relatório de
cobertura em _target/site/jacoco/index.html_ além de verificar se o limite mínimo
de cobertura, conforme configurado, é satisfeito.

- `mvn depedency:tree`<br>
Mostra a árvore de dependências (.jar).

- `mvn depedency:tree`<br>
Copia os jar(dependências) para pasta target/dependency [evita eventuais problemas de ambiente].

- `history | grep mvn`<br>
Procura todos os comandos que vc deu para o maven.

  #### Empacotando o projeto
- `mvn package`<br>
Gera o arquivo _exemplo.jar_ no diretório _target_. Observe que
o arquivo gerado não é executável. Um arquivo jar é um arquivo no formato
zip. Você pode verificar o conteúdo deste arquivo ao executar o comando `jar vft exemplo.jar`.

- `mvn package -P executavel-dir`<br>
Gera o arquivo _exemplo-dir.jar_, executável, mas dependente do diretório _jars_,
 também criado no diretório _target_. Para executar basta o comando
 `java -jar target/exemplo-dir.jar`. Observe que se o diretório _jars_ for
 removido, então este comando falha. Por último, o diretório _jars_ deve
 ser depositado no mesmo diretório do arquivo _exemplo.jar_.

- `mvn package -P executavel-unico`<br>
 Gera o jar executável correspondente ao aplicativo a ser executado via linha de comandos,
 em um único arquivo, _target/exemplo-unico.jar_,
 suficiente para ser transferido e executado. Para executá-lo basta o
 comando `java -jar target/exemplo-unico.jar`.

 - `mvn package -P api`<br>
 Gera o jar executável juntamente com todas as dependências reunidas em um único arquivo, 
 _target/api.jar_. Este arquivo jar pode ser transferido para outro diretório
  ou máquina e ser executado pelo comando `java -jar target/api.jar`. A execução e exemplos
  de chamadas são fornecidos na seção seguinte.
  
   #### Executando a aplicação e a RESTFul API
- `mvn exec:java -Dexec.mainClass="nome.completo.Classe" -Dexec.args="arg1 arg2"`<br>
Executa o método _main_ da classe indicada na configuração do _plugin_ pertinente
no arquivo pom.xml. Depende de `mvn compile`.

- `java -jar target/exemplo-unico.jar`<br>
Executa o aplicativo por meio do arquivo jar criado pelo comando `mvn package
 -P executavel-unico`, conforme comentado anteriormente. Observe que o comando
 anterior e o corrente produzem o mesmo efeito, contudo, o arquivo jar
 permite que seja enviado para um outro diretório ou outro computador,
 onde pode ser executado, enquanto o comando anterior (acima) exige,
 inclusive, a disponibilidade do Maven (o que pode ser útil em tempo de
 desenvolvimento).

- `java -jar target/api.jar` ou ainda `mvn spring-boot:run`<br>
Coloca em execução a API gerada por `mvn package -P api` na porta padrão (8080). Para fazer uso de porta
diferente use `java -jar -Dserver.port=9876 target/api.jar`, por exemplo. Requisições podem ser
submetidas conforme abaixo:
   - Abra o endereço _http://localhost:8080/ds_ no seu navegador, ou forneça 
   a seguinte URL para um dia específico
 _http://localhost:8080/ds?data=01-01-2015.
   - Via linha de comandos (curl), `curl http://localhost:8080/ds` ou `curl 
 http://localhost:8080/ds?data=01-01-200`.

   - Página HTML (há uma interface gráfica) no diretório **gui**, basta abrir
     o arquivo index.html.


  #### Documentação

- `mvn javadoc:javadoc`<br>
Produz a documentação do projeto depositada em
_target/site/apidocs/index.html_. Este comando está configurado para
o JDK 9.

## :memo: Licença

Esse projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

Feito com horas em frente ao :computer: por [Wilson Junior](http://wilsonjunior.net/)