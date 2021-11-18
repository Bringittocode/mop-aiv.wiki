# connecting

To need to add **web component** to your application at the designer part

now go to **block** part to setup and create some blocks.

> Your **URL** during installation

![URL](https://user-images.githubusercontent.com/52476329/142403066-bedcc287-e470-4790-8d39-152d813d1681.png)

> Your **SQLkey** in the configuration file.

![SQL key](https://user-images.githubusercontent.com/52476329/142403613-0391576e-d5c9-4195-859e-f513c710097d.png)

> All result variable : It is use by **MOP**

![mop-aiv_3](https://user-images.githubusercontent.com/52476329/142403979-6704b5b8-9697-44f1-883b-02bcbda31a61.png)

> Number of rows : Variable where number of rows is stored

![mop-aiv_4](https://user-images.githubusercontent.com/52476329/142404342-ab5466bd-493e-43cd-98e9-550301f23a21.png)

> Procedure that will store number of rows

![mop-aiv_5](https://user-images.githubusercontent.com/52476329/142404648-4b72cff2-f83a-4e96-a41c-efee29ed262b.png)

> web component that will run our query

![mop-aiv_6](https://user-images.githubusercontent.com/52476329/142405129-ddb8b95b-238d-444a-9348-362d64a12753.png)

> Run query procedure

![mop-aiv_7](https://user-images.githubusercontent.com/52476329/142405626-c4c9398a-7b56-4eab-93e0-e06017dd2d57.png)


# Run a query
You need to call Run Query procedure whenever you want to run a query
**PARAMETEER**
> key : The global secret key created during connecting

> query : Your query, any valid SQL query

![mop-aiv_8](https://user-images.githubusercontent.com/52476329/142409171-fcdabf39-5a56-4405-9711-990b7a14a8e2.png)

It can now be use on button click or anywhere as follow
![mop-aiv_9](https://user-images.githubusercontent.com/52476329/142409786-6075fb10-4c5c-4425-b1ec-298cb5324a5f.png)

# Bind parameter
If Your query contain parameter to bind
```sql
  SELECT * FROM `table name` WHERE `id` = ?;
```
**PARAMETEER**
> key : The global secret key created during connecting

> query : Your query, any valid SQL query

> param[] : Your parameter ( it has open and closing square bracket )

![mop-aiv_10](https://user-images.githubusercontent.com/52476329/142410674-ea401785-1837-44e4-aa2c-92ac260ede15.png)

# Get column
> create an empty list where you want to store each column result

![mop-aiv_11](https://user-images.githubusercontent.com/52476329/142411228-6e552e15-7005-4fd5-8f72-a7fec7aa6108.png)

> create a loop to store each column row

![mop-aiv_12](https://user-images.githubusercontent.com/52476329/142412567-d5e90df9-4e4f-4c9f-bf38-dc4b6a87bb42.png)

The index number is the index of your column.

if you are selecting using *
```sql
  SELECT * FROM `table name` WHERE `id` = ?;
```
then your column index will be in order of your column in your table starting at index 1

if you are selecting using names
```sql
  SELECT `name`, `email` FROM `table name` WHERE `id` = ?;
```
then your column index will be in order of your query starting at index 1

You can now put it at web component got text like this.

> You can put some block inside procedure so it will be neater 
![mop-aiv_13](https://user-images.githubusercontent.com/52476329/142413515-e2d1e470-b01f-4c8d-b248-4c2aa5b36b74.png)

# Number of rows
You can check for number of rows before getting column
> You can also check for number of rows for **INSERT STATEMENT**

![mop-aiv_14](https://user-images.githubusercontent.com/52476329/142414182-4469e87b-88a2-49e1-a3ce-8ed6b79d6c1a.png)

# Responds code

> If your query was successful

Respond code = 200

> If there is any error

Respond code = 206

# Add query
You can use the function of adding query if your query is MYSQL procedure with an out parameter

> This should be use if you already know how MYSQL procedure with an out parameter works

> Your query will be

![mop-aiv_15](https://user-images.githubusercontent.com/52476329/142415718-d0a0a325-0564-4b55-8661-4c8db97d325e.png)

# Master key
When you want to run some query from your admin app with restricted column as specified in the configuration

then you can as below

> passing wrong key will block the query

**PARAMETEER**
> key : The global secret key created during connecting

> query : Your query, any valid SQL query

> masterkey : Your master key in your configuration

![mop-aiv_16](https://user-images.githubusercontent.com/52476329/142416459-04950e53-478c-4f39-91c5-3e4f2ea01730.png)

# Show error

You can get the error message when respond code is 206
> you can get it from respond content directly

![mop-aiv_17](https://user-images.githubusercontent.com/52476329/142417560-6092ee71-0960-4d39-b3d3-2fa4bad2298c.png)





