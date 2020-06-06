Para realizar la integración con MercadoPago seguimos los siguientes pasos:

1. Tener una cuenta en MercadoPago

2. Se necesitará un dato llamado 'ACCESS_TOKEN' (El de producción, el de sandbox no sirve) el cual se obtiene ingresando a esta [url](https://www.mercadopago.com/mla/account/credentials)

3. El siguiente paso es crear 2 usuarios de prueba (Comprador y Vendedor). Para crearlos se debe ejecutar el siguiente CURL modificando el valor de 'ACCESS_TOKEN'

curl -X POST \
-H "Content-Type: application/json" \
"https://api.mercadopago.com/users/test_user?access_token=PROD_ACCESS_TOKEN" \
-d '{"site_id":"MLA"}'

4. De la misma manera que se obtuvo previamente el ACCESS_TOKEN de producción del usuario real obtenemos el del usuario VENDEDOR de prueba

5. Con [este](https://www.mercadopago.com.ar/developers/es/reference/preferences/_checkout_preferences/post/) endpoint se generará una preferencia de pago con los detalles especificados en el body del request. En el response se obtendrá el id de la preferencia de pago (También se obtiene un dato llamado init_point el cual contiene la url que redirecciona al checkout de MercadoPago).

# PRUEBA

Para realizar una prueba se debe hacer login con la cuenta de prueba COMPRADOR y clickear el link que redirecciona al checkout de mercadopago.

Para hacer uso de tarjetas de prueba revisar el siguiente [link](https://www.mercadopago.com.ar/developers/es/guides/payments/api/testing/)