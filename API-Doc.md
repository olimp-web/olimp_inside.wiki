Root API url: `http://inside.olimp-union.com/api/`

## API Visits (Мониторинг посещений лаборатории активными участниками)

### 1. Input by MAC address
**Url**: `visits/input_by_mac_addr/`  
**Description**: Отметка о входе (идентификация пользователя по MAC адресу)  
**Method**: POST  
**Request Data**: `{mac_address: "string"}`  
**Responses**: 
* 200: ``
* 404: `{'error': "Mac address not found"}`

### 2. Output by MAC address
**Url**: `visits/output_by_mac_addr/`  
**Description**: Отметка о выходе (идентификация пользователя по MAC адресу)  
**Method**: POST  
**Request Data**: `{mac_address: "string"}`  
**Responses**: 
* 200: ``
* 404: `{'error': "Mac address not found"}`

### 3. Visits List
**Url**: `visits/`  
**Description**: Список посещений  
**Method**: Get

### 4. Visit Filter
**Url**: `visits/`

**Description**: `Фильтрация пользователей по дате и пользователю`

**Method**: GET

**Request Data**: `?user=test@olimp.com&date_from=2019-11-15&date_to=2019-11-17`