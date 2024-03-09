# Post schema:
```
{
    title: string
    content: string
    author: string (name for now, maybe we will use an ID later)
    date: string (ISO format)
    id: string
    likes: number
}
```
# User schema
```
{
    name: string
}
```
# Comment schema
```
{
    "post": "c6d5e4f3",
    "author": "DavidLee",
    "likes": 14,
    "id": "u8v9w0x1",
    "date": "2023-04-22T16:15:00.000Z",
    "content": "Thanks for answering my questions!"
}

(I don't really know how to document data schema, so if anyone knows a better way, please change it)