Documento Estrategia de Pruebas

Pruebas Componente Autorizador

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

Pruebas Componente Empresas

Prueba Componente Perfiles

Prueba componente Validador

Prueba componente Gateway
