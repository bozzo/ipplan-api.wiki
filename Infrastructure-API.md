Infrastructure API
==================

Get infrastructures list
------------------------

`GET /api/infras`

Filter by page size and page number

`GET /api/infras?size={page_size}&number={page_number}`

Filter by group

`GET /api/infras?group={group_name}`

You can also apply page filter on filter by group

Add infrastructure
------------------

`POST /api/infras`

Get infrastructure
------------------

`GET /api/infras/{infraId}`

Update infrastructure
---------------------

`PUT /api/infras/{infraId}`

Delete infrastructure
---------------------

`DELETE /api/infras/{infraId}`
