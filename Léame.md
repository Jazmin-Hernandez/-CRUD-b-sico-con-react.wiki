CRUD simple con reactjs nodejs mysql

Como correr
1. Clone this repository
2. Export database
3. Open dir server-react
4. Run server, type PORT=5500 node bin/www
5. Back to root dir, then type npm-start
6. Done. 
Base de datos de configuración
vaya a server-react/bin/db.js y luego edite con el suyo

    var conexión = mysql.createConnection({
        anfitrión: 'localhost',
        usuario: 'raíz',
        clave: '',
        base de datos: 'db_mhs'
    });