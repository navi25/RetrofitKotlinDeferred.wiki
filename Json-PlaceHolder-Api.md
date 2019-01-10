[A Fake Online REST API for Testing and Prototyping](https://jsonplaceholder.typicode.com ) 

JSONPlaceholder comes with a set of 6 common resources:

* [/posts](https://jsonplaceholder.typicode.com/posts)	100 posts
* [/comments](https://jsonplaceholder.typicode.com/comments)	500 comments
* [/albums](https://jsonplaceholder.typicode.com/albums)	100 albums
* [/photos](https://jsonplaceholder.typicode.com/photos)	5000 photos
* [/todos](https://jsonplaceholder.typicode.com/todos)	200 todos
* [/users](https://jsonplaceholder.typicode.com/users)	10 user

## A simple example

```kotlin

//Data Model for Post
data class PlaceholderPosts(
    val id: Int,
    val userId : Int,
    val title: String,
    val body: String
)

//ApiFactory to create jsonPlaceHolder Api
object Apifactory{
    fun retrofit() : Retrofit = Retrofit.Builder()
                .client(OkHttpClient().newBuilder().build())
                .baseUrl("https://jsonplaceholder.typicode.com")
                .addConverterFactory(MoshiConverterFactory.create())
                .addCallAdapterFactory(CoroutineCallAdapterFactory())
                .build()   

    val placeHolderApi : PlaceholderApi = retrofit().create(PlaceholderApi::class.java)
} 

//A retrofit Network Interface for the Api
interface PlaceholderApi{
    @GET("/posts")
    fun getPosts() : Deferred<Response<List<PlaceholderPosts>>>
}

//Finally making the call
GlobalScope.launch(Dispatchers.Main) {
    val postRequest = service.getPosts() // Making Network call
    try {
        val response = postRequest.await()
        val posts = response.body() // This is List<PlaceholderPosts> 
    }catch (e: Exception){

    }
}
```