Subnet API
=========

Get subnets list
----------------

`GET /api/infras/{infraId}/subnets`

Filter by page size and page number

`GET /api/infras/{infraId}/subnets?size={page_size}&number={page_number}`

Search by ip

`GET /api/infras/{infraId}/subnets?ip={ip_address}`

You can also search by ip and filter by page

Add subnet
----------

`POST /api/infras/{infraId}/subnets`

Get subnet
----------

`GET /api/infras/{infraId}/subnets/{subnetId}`

Update subnet
-------------

`PUT /api/infras/{infraId}/subnets/{subnetId}`

Delete subnet
-------------

`DELETE /api/infras/{infraId}/subnets/{subnetId}`