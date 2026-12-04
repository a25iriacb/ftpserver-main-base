Instala o paquete vsftpd nun servidor e configurao cumprindo todos estes requisitos. Para as probas necesitarás un usuario anónimo, catro usuarios locais, dous usuarios virtuais e, polo menos, un equipo cliente (para a proba de sesións simultáneas son necesarios tres).

    Mensaxe de benvida. Ao conectar, o servidor debe amosar un ASCII art do personaxe «Gandalf o Gris». Como ocupa varias liñas, ten que ir nun ficheiro (banner_file).
    Escritura dos usuarios locais. Habilita a escritura aos usuarios locais. Os ficheiros que suban non deben ter permiso de execución para o grupo nin para outros, pero o propietario conserva o de escritura.
    Usuarios engaiolados. Crea catro usuarios locais. Dous deles quedarán engaiolados no seu directorio persoal e só poderán escribir no subdirectorio public_html; os outros dous poderán navegar por todo o sistema de ficheiros do servidor.
    Acceso anónimo. Habilita o acceso anónimo co directorio /sauron como raíz. O usuario anónimo poderá subir ficheiros e crear directorios, e o propietario dos ficheiros subidos será o usuario saruman.
    FTP seguro. Instala un certificado dixital para cifrar o inicio de sesión e as transferencias de todos os usuarios locais e virtuais. Proba a conexión cifrada desde un cliente.
    Tempos de espera. O tempo máximo de inactividade da sesión é de 60 segundos e o das transferencias paradas é de 90 segundos.
    Límite de sesións. Non poden conectarse máis de 4 sesións simultáneas en total, nin máis de 2 desde un mesmo enderezo IP.
    Rexistro. O ficheiro de rexistro será /var/log/ftp.log.

Pistas

    O ficheiro de rexistro propio de vsftpd configúrase con vsftpd_log_file, e xferlog_enable=YES ten que estar activo.
    Para quitar o permiso de execución a grupo e outros, a máscara debe ser 011. Ten en conta que con file_open_mode=0666 (o valor por defecto) os ficheiros nunca reciben o permiso x, nin sequera o propietario. Se queres que o propietario o conserve, usa file_open_mode=0777 (sección 3).
    A raíz dunha gaiola chroot non pode ser escribible (sección 4). Para o usuario anónimo, /sauron tampouco o será, e as subidas farase a un subdirectorio, por exemplo /sauron/subidas.
    Para que cada usuario local teña un comportamento distinto, usa chroot_local_user xunto con chroot_list_enable (sección 4).
    Despois de cada cambio na configuración hai que reiniciar o servizo.
