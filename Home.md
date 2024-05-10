# Odoo

This plugin contains:
* [[Odoo DataList Binder|Home#Odoo DataList Binder]]
* [[Odoo DataList Filter|Home#Odoo DataList Filter]]
* [[Odoo Form Load Binder|Home#Odoo Form Load Binder]]
* [[Odoo Form Multirow Binder|Home#Odoo Form Multirow Binder]]
* [[Odoo Form Store Binder|Home#Odoo Form Store Binder]]
* [[Odoo Options Binder|Home#Odoo Options Binder]]
* [[Odoo Read Hash Variable|Home#Odoo Read Hash Variable]]

## Odoo DataList Binder

### Plugin Type

Datalist Binder

### Overview

Load data from database via Odoo.

![Odoo DataList Binder](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/a3bcc044-9f7e-4eee-aa19-0a676d80c41c)

### Plugin Properties

* _Base URL_ - Host URL
* _Database_ - Database name
* _User_ - Authorized user
* _API Key_ - API Key
* _Model_ - Table name from database

## Odoo DataList Filter

### Plugin Type

Datalist Filter

### Overview

Filter DataList using library from [DataList Filter](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/tree/master).

![Odoo DataList Filter](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/87aae38d-5d6a-4fcf-9240-20cbfcb98e31)

### Plugin Properties

* _Filtered Using_ - Filter the datalist using the given options
     * _Text Field_ - FIlter the datalist using text field
     * _Multiple Select_ - FIlter the datalist using select box
     * _Date Time_ - FIlter the datalist using date time start and date time end

## Odoo Form Load Binder

### Plugin Type

Form Load Binder

### Overview

![Odoo Form Load Binder](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/24197ef6-ebba-40ec-a673-079f4fd2eee4)

### Plugin Properties

* _Base URL_ - Host URL
* _Database_ - Database name
* _User_ - Authorized user
* _API Key_ - API Key
* _Model_ - Table name from database

![Odoo Form Load Binder Properties](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/38494cb2-9b0a-478d-8138-a6d9154d0169)

## Odoo Form Multirow Binder

### Plugin Type

Form Load Binder, Form Store Binder

### Overview

![Odoo Form Multirow Binder](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/8571a8cd-a044-447b-8de0-0b99f91d714e)

### Plugin Properties

* _Base URL_ - Host URL
* _Database_ - Database name
* _User_ - Authorized user
* _API Key_ - API Key
* _Model_ - Table name from database

![Odoo Form Multirow Binder Properties](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/21ea562b-7f51-4f2b-8ea7-fcf99f3bfdf2)

## Odoo Form Store Binder

### Plugin Type

Form Store Binder

### Overview

![Odoo Form Store Binder](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/3479d8ec-6a96-4593-9614-a5dad934f95e)

### Plugin Properties

* _Base URL_ - Host URL
* _Database_ - Database name
* _User_ - Authorized user
* _API Key_ - API Key
* _Model_ - Table name from database

![Odoo Form Store Binder Properties](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/b5e82301-cecf-43ad-81f1-1a5be101d537)

## Odoo Options Binder

### Plugin Type

Form Options Binder

### Overview

![Odoo Options Binder](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/b11a65d6-3950-4f60-baf0-deac4eebbdfb)

### Plugin Properties

* _Base URL_ - Host URL
* _Database_ - Database name
* _User_ - Authorized user
* _API Key_ - API Key
* _Model_ - Table name from database

![Odoo Options Binder Properties](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/17bd0422-9086-488c-97d8-55a7388e69e3)


## Odoo RPC Tool

### Plugin Type

Process Tool

### Overview

![Odoo RPC Tool](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/b87ef702-67d8-453e-bd15-4e1358fb0949)

### Plugin Properties

* _Base URL_ - Host URL
* _Database_ - Database name
* _User_ - Authorized user
* _API Key_ - API Key
* _Model_ - Table name from database

![Odoo RPC Tool Properties_1](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/d7391303-713e-4b2d-9a5b-719425a0c888)

* _Method_
     * _Read_
     * _Write_
     * _Create_
     * _Delete_
* _Record ID_

![Odoo RPC Tool Properties_2](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/757c55d8-abfa-4d69-bc57-595307d900c7)

* _Record_
     * _Field_
     * _Workflow Variable_
* _Form_

![Odoo RPC Tool Properties_3](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/d0d0fce0-f4c4-4413-b435-4961cb2f1fbb)

## Odoo Read Hash Variable

### Plugin Type

Hash Variable

### Overview

Read data using Odoo RPC from database. This plugin is using [External API](https://odoo.com/documentation/17.0/developer/reference/external_api.html#external-api) library.

![Odoo Read RPC](https://github.com/kinnara-digital-studio/kecak-plugins-odoo/assets/163494849/6822eb46-c366-40ae-94a6-0f886671732a)

### Plugin Properties

* _baseUrl_ - Host URL
* _user_ - Authorized user
* _apiKey_ - API Key
* _database_ - Database name
* _model_ - Table name from database
* _id_ - Rows from the table
* _column_ - Column names of the table

