## Preparar ambiente de desenvolvimento para Java e PHP no Windows64

1. Baixar e instalar o ([Git](https://git-scm.com/download/win))

2. Baixar e instalar o ([VS Code](https://aka.ms/win32-x64-user-stable))

3. Baixa e instalar o ([JDK](https://www.oracle.com/br/java/technologies/javase/javase-jdk8-downloads.html)) com Java SDK 11 -- observe a pasta de instalação 

        3.1 - Adicionar JAVA_HOME a variavel PATH do windows
        3.1.1 - digite "Powershell" no windows e abra o terminal
        3.1.2 - digite os seguintes comandos:
        
            [Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Java\jdk-14.0.1", "Machine")
            $OLDPATH = [System.Environment]::GetEnvironmentVariable('PATH','machine')
            $JAVAPATH = [System.Environment]::GetEnvironmentVariable('JAVA_HOME','machine')
            $NEWPATH = "$OLDPATH;$JAVAPATH\bin"
            [Environment]::SetEnvironmentVariable("PATH", "$NEWPATH", "Machine")

        3.1.3 - Verificar com o comando java -version, após fechar e abrir o terminal

4. Baixar e instalar o servidor ([Apache Tomcat](https://downloads.apache.org/tomcat/tomcat-9/v9.0.39/bin/apache-tomcat-9.0.39.exe)) 9

5. Instalar o ([Visual C++ Package](https://www.microsoft.com/en-us/download/details.aspx?id=30679)) 

6. Baixar o ([PHP](https://windows.php.net/downloads/releases/php-7.4.12-nts-Win32-vc15-x64.zip)) 7.4 

        6.1 - Descompactar na pasta C:\php74 
        6.2 - Adiciona a pasta a variavel de ambiente de sistema PATH 
            6.2.1 - Abrir o PowerShell como Administrador e digitar os comandos:
                $OLDPATH = [System.Environment]::GetEnvironmentVariable('PATH','machine')
                $NEWPATH = "$OLDPATH;C:\php74"
                [Environment]::SetEnvironmentVariable("PATH", "$NEWPATH", "Machine")
       6.2.2 - Verificar com o comando php -v, após fechar e abrir o terminal






