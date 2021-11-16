# Users
<table>
<thead>
  <th>Column Name
  <th>Data Types
  <th>Details

<tbody>
  <tr>
  <td>id
  <td>int
  <td>not null, primary key
  <tr>
  <td>email
  <td>varchar
  <td>not null, unique
  <tr>
  <td>hashedPassword
  <td>stringBinary
  <td>not null
  <tr>
  <td>userName
  <td>string
  <td>not null, unique
  <tr>
  <td>created_at
  <td>timestamp
  <td>
  <tr>
  <td>avatar
  <td>string
  <td>
</table>

# Posts
<table>
<thead>
  <th>Column Name
  <th>Data Types
  <th>Details

<tbody>
  <tr>
  <td>id
  <td>int
  <td>not null, primary key
  <tr>
  <td>imageUrl
  <td>string
  <td>not null
  <tr>
  <td>foreignKey points to users.id
  <td>userId
  <td>int
  <tr>
  <td>createdAt
  <td>timestamp
  <td> 
</table>


# Comments
<table>
<thead>
  <th>Column Name
  <th>Data Types
  <th>Details

<tbody>
  <tr>
  <td>id
  <td>int
  <td>not null, primary key
  <tr>
  <td>userId
  <td>int
  <td>foreignKey --> users.id, not null
  <tr>
  <td>postId
  <td>int
  <td>foreignKey ---> posts.id, not null
  <tr>
  <td>content
  <td>string
  <td>not null
  <tr>
  <td>createdAt
  <td>date
  <td>not null
  <tr>
</table>

# Follows
<table>
<thead>
  <th>Column Name
  <th>Data Types
  <th>Details

<tbody>
  <tr>
  <td>id
  <td>int
  <td>not null, primary key
  <tr>
  <td>userId
  <td>int
  <td>not null, foreignKey ---> users.id
  <tr>
  <td>followId
  <td>int
  <td>not null, foreignKey ---> users.id
  <tr>
</table>