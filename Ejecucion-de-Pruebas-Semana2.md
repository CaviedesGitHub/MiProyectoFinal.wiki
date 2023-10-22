## Ejecución de Pruebas   

Básicamente esta semana se realizaran pruebas unitarias y de integración de los componentes desarrollados: Auth, Empresas(incluye dominio proyectos y perfiles de proyectos), Perfiles, Validador y Gateway.

### Documento Estrategia de Pruebas

* [Estrategia de Pruebas ver Pdf](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/archivos/Entrega2Final.pdf)
* [Estrategia de Pruebas ver Word](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/archivos/Entrega2Final.docx)

### Códigos de Prueba

**Pruebas Componente Autorizador**

    def test_prueba_usuario(self):
        headers={
            'Content-Type': 'application/json',
            'Authorization': 'Bearer {}'.format(self.tokenfijo)
        }

        endpoint_usuario='/auth/signup'

        unico=str(uuid.uuid1())
        nombre_usuario="User"+unico
        nuevo_usuario={
            "nombre":nombre_usuario,
            "password":"12345",
            "password2":"12345",
            "tipo":"EMPRESA"
        }


        solicitud_crear=self.client.post(endpoint_usuario, 
                                                data=json.dumps(nuevo_usuario), 
                                                headers=headers)
        respuesta_crear=json.loads(solicitud_crear.get_data())
        self.assertEqual(respuesta_crear['mensaje'], "usuario creado exitosamente")
        self.assertEqual(solicitud_crear.status_code, 200)


        endpoint_login='/auth/login'
        usuario_login={
                "nombre":nombre_usuario,
                "password":"12345"
        }
        solicitud_login=self.client.post(endpoint_login, 
                                                data=json.dumps(usuario_login), 
                                                headers=headers)
        respuesta_login=json.loads(solicitud_login.get_data())
        self.assertEqual(respuesta_login['mensaje'], "Inicio de sesión exitoso")
        self.assertEqual(solicitud_login.status_code, 200)


        endpoint_login='/auth/login'
        usuario_login={
                "nombre":"XyZ12345QwertY09",
                "password":"nopass"
        }
        solicitud_login=self.client.post(endpoint_login, 
                                                data=json.dumps(usuario_login), 
                                                headers=headers)
        respuesta_login=json.loads(solicitud_login.get_data())
        self.assertEqual(respuesta_login['mensaje'], "LogIn Incorrecto.")
        self.assertEqual(solicitud_login.status_code, 404)

**Pruebas Componente Empresas**   

    def test_ping(self):
        endpoint_ping='/empresas/ping'
        solicitud_ping=self.client.get(endpoint_ping)
        respuesta_ping=json.loads(solicitud_ping.get_data())
        msg=respuesta_ping["Mensaje"]
        self.assertEqual(solicitud_ping.status_code, 200)
        self.assertIn("Pong", msg)

    def test_crea_empresa(self):
        headers={
            'Content-Type': 'application/json',
            'Authorization': 'Bearer {}'.format(self.tokenfijo)
        }

        endpoint_empresa='/empresas'

        unico=str(uuid.uuid1())
        nombre_empresa="Nombre Empresa"+unico
        correo=nombre_empresa+'@correo.com'
        usuario=random.randint(10000, 100000000)
        nueva_empresa={
            "nombre":nombre_empresa,
            "tipo":"Comercio",
            "correo":correo,
            "celular":"3042384590",
            "contacto":"Lep Corp14",
            "pais":"Colombia",
            "ciudad":"Valledupar",
            "direccion":"Calle 7 # 11 - 10",
            "id_usuario":usuario,
            "is_active":True,
            "estado":"ACTIVO"
        }

        solicitud_crear=self.client.post(endpoint_empresa, 
                                                data=json.dumps(nueva_empresa), 
                                                headers=headers)
        respuesta_crear=json.loads(solicitud_crear.get_data())
        print(respuesta_crear['Empresa']['correo'])
        #jj=respuesta_crear['Seleccion'][0]
        self.assertEqual(respuesta_crear['Empresa']['correo'], correo)
        self.assertEqual(solicitud_crear.status_code, 201)

    def test_consulta_empresa(self):
        headers={
            'Content-Type': 'application/json',
            'Authorization': 'Bearer {}'.format(self.tokenfijo)
        }

        endpoint_empresa='/empresas'

        unico=str(uuid.uuid1())
        nombre_empresa="Nombre Empresa"+unico
        correo=nombre_empresa+'@correo.com'
        usuario=random.randint(10000, 100000000)
        nueva_empresa={
            "nombre":nombre_empresa,
            "tipo":"Comercio",
            "correo":correo,
            "celular":"3042384590",
            "contacto":"Lep Corp14",
            "pais":"Colombia",
            "ciudad":"Valledupar",
            "direccion":"Calle 7 # 11 - 10",
            "id_usuario":usuario,
            "is_active":True,
            "estado":"ACTIVO"
        }

        solicitud_crear=self.client.post(endpoint_empresa, 
                                                data=json.dumps(nueva_empresa), 
                                                headers=headers)
        respuesta_crear=json.loads(solicitud_crear.get_data())
        num_emp=respuesta_crear['Empresa']['id']

        endpoint_consulta_empresa='/empresa/'+str(num_emp)
        solicitud_consulta=self.client.get(endpoint_consulta_empresa)
        respuesta_consulta=json.loads(solicitud_consulta.get_data())
        self.assertEqual(respuesta_consulta['id'], num_emp)
        self.assertEqual(respuesta_consulta['id_usuario'], usuario)
        self.assertEqual(solicitud_consulta.status_code, 200)        

    def test_crea_proyecto(self):
        headers={
            'Content-Type': 'application/json',
            'Authorization': 'Bearer {}'.format(self.tokenfijo)
        }

        endpoint_empresa='/empresas'

        unico=str(uuid.uuid1())
        nombre_empresa="Nombre Empresa"+unico
        correo=nombre_empresa+'@correo.com'
        usuario=random.randint(10000, 100000000)
        nueva_empresa={
            "nombre":nombre_empresa,
            "tipo":"Comercio",
            "correo":correo,
            "celular":"3042384590",
            "contacto":"Lep Corp14",
            "pais":"Colombia",
            "ciudad":"Valledupar",
            "direccion":"Calle 7 # 11 - 10",
            "id_usuario":usuario,
            "is_active":True,
            "estado":"ACTIVO"
        }

        solicitud_crear=self.client.post(endpoint_empresa, 
                                                data=json.dumps(nueva_empresa), 
                                                headers=headers)
        respuesta_crear=json.loads(solicitud_crear.get_data())
        num_emp=respuesta_crear['Empresa']['id']

        nuevo_proyecto={
            "nombre":"Nombre Proyecto de Prueba",
            "descripcion":"Descripcion del Proyecto de Prueba"
        }

        endpoint_crea_proyecto='/empresas/'+str(num_emp)+'/proyectos'
        solicitud_crea_proyecto=self.client.post(endpoint_crea_proyecto,
                                                 data=json.dumps(nuevo_proyecto), 
                                                 headers=headers)
        respuesta_crea_proyecto=json.loads(solicitud_crea_proyecto.get_data())
        self.assertEqual(respuesta_crea_proyecto['Proyecto nuevo: ']['nombre'], "Nombre Proyecto de Prueba")
        self.assertEqual(respuesta_crea_proyecto['Proyecto nuevo: ']['id_emp'], num_emp)
        self.assertEqual(solicitud_crea_proyecto.status_code, 200)        

    def test_crea_perfiles(self):
        headers={
            'Content-Type': 'application/json',
            'Authorization': 'Bearer {}'.format(self.tokenfijo)
        }

        endpoint_empresa='/empresas'

        unico=str(uuid.uuid1())
        nombre_empresa="Nombre Empresa"+unico
        correo=nombre_empresa+'@correo.com'
        usuario=random.randint(10000, 100000000)
        nueva_empresa={
            "nombre":nombre_empresa,
            "tipo":"Comercio",
            "correo":correo,
            "celular":"3042384590",
            "contacto":"Lep Corp14",
            "pais":"Colombia",
            "ciudad":"Valledupar",
            "direccion":"Calle 7 # 11 - 10",
            "id_usuario":usuario,
            "is_active":True,
            "estado":"ACTIVO"
        }

        solicitud_crear=self.client.post(endpoint_empresa, 
                                                data=json.dumps(nueva_empresa), 
                                                headers=headers)
        respuesta_crear=json.loads(solicitud_crear.get_data())
        num_emp=respuesta_crear['Empresa']['id']

        nuevo_proyecto={
            "nombre":"Nombre Proyecto de Prueba",
            "descripcion":"Descripcion del Proyecto de Prueba"
        }

        endpoint_crea_proyecto='/empresas/'+str(num_emp)+'/proyectos'
        solicitud_crea_proyecto=self.client.post(endpoint_crea_proyecto,
                                                 data=json.dumps(nuevo_proyecto), 
                                                 headers=headers)
        respuesta_crea_proyecto=json.loads(solicitud_crea_proyecto.get_data())
        num_proy=respuesta_crea_proyecto['Proyecto nuevo: ']['id']

        endpoint_perfiles='/empresas/proyectos/'+str(num_proy)+'/perfiles'
        nuevo_perfil={
                "nombre":"Nombre Perfil de prueba",
                "lstHabils":[1,5,10]
        }
        solicitud_crear_perfil=self.client.post(endpoint_perfiles, 
                                                data=json.dumps(nuevo_perfil), 
                                                headers=headers)
        respuesta_crear_perfil=json.loads(solicitud_crear_perfil.get_data())

        self.assertEqual(respuesta_crear_perfil['Perfil nuevo: ']['id_proy'], num_proy)
        self.assertEqual(respuesta_crear_perfil['Perfil nuevo: ']['id_cand'], 0)
        self.assertEqual(solicitud_crear_perfil.status_code, 200)     

**Prueba Componente Perfiles**   

    def test_ping(self):
        endpoint_ping='/perfiles/ping'
        solicitud_ping=self.client.get(endpoint_ping)
        respuesta_ping=json.loads(solicitud_ping.get_data())
        msg=respuesta_ping["Mensaje"]
        self.assertEqual(solicitud_ping.status_code, 200)
        self.assertIn("Pong", msg)


    def test_crea_perfil(self):
        headers={
            'Content-Type': 'application/json',
            'Authorization': 'Bearer {}'.format(self.tokenfijo)
        }

        endpoint_perfil='/perfil/crear'

        lstHabils=[]
        for i in range(7):
            num = random.randint(1, 56)  #57-80    81-90
            if num in lstHabils:
                print("Numero aleatorio existe")
            else:
                lstHabils.append(num)

        for i in range(3):
            num = random.randint(57, 80)  #57-80    81-90
            if num in lstHabils:
                print("Numero aleatorio existe")
            else:
                lstHabils.append(num)
        
        for i in range(1):
            num = random.randint(81, 90)  #57-80    81-90
            if num in lstHabils:
                print("Numero aleatorio existe")
            else:
                lstHabils.append(num)
        lstHabils.sort()
        habils={
            "lstHabils":lstHabils
        }  #[1,10,15,20,30,40,50,70,85]


        solicitud_crear=self.client.post(endpoint_perfil, 
                                                data=json.dumps(habils), 
                                                headers=headers)
        respuesta_crear=json.loads(solicitud_crear.get_data())
        id_perfil=respuesta_crear['id_perfil']
        self.assertIn("Perfil", respuesta_crear['Mensaje'])
        self.assertEqual(solicitud_crear.status_code, 200)

        endpoint_consulta_perfil='/perfil/consultar'
        solicitud_consulta_perfil=self.client.get(endpoint_consulta_perfil, 
                                                data=json.dumps(habils), 
                                                headers=headers)
        respuesta_consulta_perfil=json.loads(solicitud_consulta_perfil.get_data())
        self.assertEqual(respuesta_consulta_perfil['id_perfil'], id_perfil)
        self.assertEqual(solicitud_consulta_perfil.status_code, 200)

**Prueba componente Validador** 

    def test_ping(self):
        endpoint_ping='/validador/ping'
        solicitud_ping=self.client.get(endpoint_ping)
        respuesta_ping=json.loads(solicitud_ping.get_data())
        msg=respuesta_ping["Mensaje"]
        self.assertEqual(solicitud_ping.status_code, 200)
        self.assertIn("Pong", msg)

    def test_valida_perfiles(self):
        headers={
            'Content-Type': 'application/json',
            'Authorization': 'Bearer {}'.format(self.tokenfijo)
        }

        endpoint_validador='/validador/perfiles'

        entrada={"lstHabils":[1,2,3,4,5,6,7,8,9,10,57,58,59,60,81]}

        solicitud_validar=self.client.post(endpoint_validador, 
                                                data=json.dumps(entrada), 
                                                headers=headers)
        respuesta_validacion=json.loads(solicitud_validar.get_data())
        print(respuesta_validacion)
        jj=respuesta_validacion['Seleccion'][0]
        self.assertEqual(jj['id_cand'], 500)
        self.assertEqual(solicitud_validar.status_code, 200)

**Prueba componente Gateway**   

    def test_ping(self):
        endpoint_ping='/gateway/ping'
        solicitud_ping=self.client.get(endpoint_ping)
        respuesta_ping=json.loads(solicitud_ping.get_data())
        msg=respuesta_ping["Mensaje"]
        self.assertEqual(solicitud_ping.status_code, 200)
        self.assertIn("Pong", msg)

    def test_cumplen_perfil(self):
        endpoint_cumplen='/cumplenPerfil/309'
        solicitud_cumplen=self.client.get(endpoint_cumplen)
        respuesta_cumplen=json.loads(solicitud_cumplen.get_data())
        self.assertEqual(solicitud_cumplen.status_code, 200)
        #self.assertEqual(respuesta_cumplen["Respuesta"]["Seleccion"][0]["id_cand"], 500)

    def test_consulta_empresa(self):
        endpoint_empresa='/empresa/1'
        solicitud_empresa=self.client.get(endpoint_empresa)
        respuesta_empresa=json.loads(solicitud_empresa.get_data())
        self.assertEqual(solicitud_empresa.status_code, 200)
        self.assertEqual(respuesta_empresa["id"], 1)
