## Error de Conexión a Base de Datos

**Síntomas:** `Connection refused` o timeouts
**Solución:**

1. Verificar que el servicio de BD esté corriendo
2. Revisar variables de entorno
3. Comprobar conectividad de red


## Errores de Conexión y Configuración S3

### Error de Conexión a AWS S3
**Síntomas:** `NetworkingError`, `Connection timeout`, `ENOTFOUND`
**Posibles Causas:**
- Problemas de conectividad de red
- DNS no resuelve correctamente los endpoints de AWS
- Firewall bloqueando conexiones HTTPS

**Solución:**
1. Verificar conectividad a internet
2. Probar resolución DNS: `nslookup s3.amazonaws.com`
3. Revisar configuración de proxy/firewall
4. Verificar región correcta en configuración

### Error de Credenciales AWS
**Síntomas:** `CredentialsError`, `The AWS Access Key Id you provided does not exist`
**Mensaje típico:**
```
InvalidAccessKeyId: The AWS Access Key Id you provided does not exist in our records
```

**Solución:**
1. Verificar variables de entorno de fichero env:
   ```bash
   BUCKET_NAME='tu_bucket_name'
   BUCKET_REGION='tu_bucket_region'
   ACCESS_KEY='tu_access_key'
   SECRET_ACCESS='tu_secret_access'
   ```
2. Confirmar que las credenciales están activas en AWS Console
3. Revisar permisos IAM del usuario
4. Verificar formato correcto (sin espacios extra)

### Error de Permisos S3
**Síntomas:** `AccessDenied`, `Forbidden`
**Mensaje típico:**
```
AccessDenied: Access Denied
```

**Solución:**
1. Verificar política IAM del usuario:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:PutObject",
           "s3:GetObject",
           "s3:DeleteObject"
         ],
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }
   ```
2. Confirmar que el bucket existe
3. Revisar políticas del bucket
4. Verificar región correcta

## Errores de Operaciones S3

### Error de Bucket No Encontrado
**Síntomas:** `NoSuchBucket`
**Mensaje típico:**
```
NoSuchBucket: The specified bucket does not exist
```

**Solución:**
1. Verificar nombre del bucket en variables de entorno
2. Confirmar que el bucket existe en AWS Console
3. Verificar región del bucket vs región configurada
4. Revisar typos en el nombre del bucket

### Error de Objeto No Encontrado
**Síntomas:** `NoSuchKey`
**Mensaje típico:**
```
NoSuchKey: The specified key does not exist
```

**Solución:**
1. Verificar que la imagen fue subida correctamente
2. Revisar logs de subida de archivos
3. Comprobar que el nombre de archivo coincide
4. Verificar que no se eliminó accidentalmente


### Error de URL Firmada
**Síntomas:** `SignatureDoesNotMatch`, URLs que no funcionan

**Solución:**
1. Verificar configuración de región
2. Confirmar que las credenciales tienen permisos de lectura
3. Revisar tiempo de expiración:
   ```javascript
   const url = await getSignedUrl(s3, command, { expiresIn: 3600 });
   ```
4. Verificar que el objeto existe antes de generar URL

