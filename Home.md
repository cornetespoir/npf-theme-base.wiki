Before going into any of this, I highly recommend looking at the [already existent official NPF documentation](https://github.com/tumblr/docs/blob/master/npf-spec.md)

This is intended for anyone who might find the official one overwhelming and need a more visual example of it being used in a theme. It will also be specific to my base to explain how I constructed everything. 

# Getting started

Like the official documentation states, the `{NPF}` variable gives us a JSON object representation of a post. This gives us access to a lot more information than the original theme documentation gave us, including access to new/future features. 

I started off by making an array called Posts and then used the `{block:Posts}{/Block:Posts}` block to push the new information to the array.
The reason I did it this way is because the post block is used to render each post on the page.
This means for post 1, it's going to push an object that includes the id, note count,  NPF variable, etc, for that post. And it will do that for each post on the page. 

The NPF variable itself only gives us information about the post _content_. This means we get the original content, trails + blog information for the posts in those trails, and text formatting/layouts. Anything else, like note count or tags, is not there, so I'm adding them into the object for the post. 

Here is a simple example of this with only the id, note count, permalink, and NPF variable

```JS
 {block:Posts}
    posts.push({
        id: `{JSPostID}`, 
        {block:NoteCount}
        noteCount: `{JSNoteCountWithLabel}`, 
        {/block:NoteCount}
        permalink: `{JSPermalink}`,
        npf: JSON.parse({JSNPF})
    })
 {/block:Posts}
```

> Notice I am adding JS before these variables, like `{JSNPF}` instead of just `{NPF}`. This makes the variable into a string first, which is necessary for these values to be used in our script. This is also necessary in the case of, for example, closing script tags in an NPF post's text content. Closing script tags will be interpreted as an HTML closing tag and 'end' the script tag, even if it's in a string. If you do not want to use the JS prefix, you can also choose to wrap the regular variables in quotes, though it does the same thing as the JS prefix.

If we were to add `console.log(posts)` to our code and go to the blog page, it should look something like this in the dev tools

![image](https://user-images.githubusercontent.com/35387318/224510293-5ed2c3da-ccb3-44fc-8f04-c46dbdbc3440.png)

And if we expand one of those post objects, we can see all of the things we listed above

![image](https://user-images.githubusercontent.com/35387318/224510304-090862ec-b42f-45d5-9fb2-8108338fd555.png)

And by expanding one of the posts' npf objects, we can see all of the information the NPF variable gives us

![image](https://user-images.githubusercontent.com/35387318/224510583-0740835f-e096-4e37-be5b-b8f7924894fe.png)

So how do we get all of that information and put it on the page? 
We can break this into 3 parts
1. We need to separate this array so we can construct each individual post
2. We're going to take the data and give it proper containers, classes, etc, and append that to the post we created
3. We need to append the post to the post container

To separate each post, we can loop through our post array. I'm choosing to name the individual post "post" for simplicity and readability, but it does not have to be called this. 

```JS
for (const post of posts) {
```

Inside of this loop I started setting some variables that are optional, but will make it easier to read

```JS
    let npf = post.npf
    let permalink = post.permalink
    let article = document.createElement('article')
    article.id = `post-${ post.id }`
```

At the end of the loop we're appending each article to the container that we set at the beginning of the script

```JS 
container.append(article)
```

But let's take a closer look at how each section is being added to the post

## Reblog headers

Here I'm checking for if there is a reblog trail, and if there is, we'll start mapping through all of those trails (each reblog/reply to the post), and start creating containers for the reblog header and post content

```JS
 if (npf.trail) {
        npf.trail.map((trail, index) => {
            // create header and content 
            let trailed = document.createElement('div')
            let header = document.createElement('div')
            if (index === 0) {
                header.classList.add('original-poster')
            }
            header.classList.add('reblog-header')
            if (trail.blog) {
                header.append(createHeader(trail.blog.name, trail.blog.url, trail.blog.can_be_followed, trail.blog.tumblrmart_accessories))
            } else {
                let brokenBlog = document.createElement('span')
                brokenBlog.classList.add('broken-blog', 'usernames')
                brokenBlog.innerHTML = trail.broken_blog_name
                header.append(brokenBlog)
            }
            trailed.append(createRows(post.id, trail.content, trail.layout, permalink, trail.blog))
            // add header and trail to the post element
            article.append(header, trailed)
        })
    }
```

You can also see here that I have two separate functions for the header and content. 

For createHeader(), we're passing in the values for the blog name, url, if it can be followed, and if there is any value for tumblrmart accessories (checkmarks)

```JS
function createHeader(blogName, blogURL, active, tumblrmart_accessories) {
    // create reblog header link and avatar img
    let reblogHeader = document.createElement('a')
    reblogHeader.href = blogURL
    let userAvatar = `<img class="user-avatar" src="https://api.tumblr.com/v2/blog/${ blogName }/avatar/64">`
    // will only show the image if a user is active
    reblogHeader.innerHTML = `${active ? userAvatar : ''} <span class="active-${ active } usernames">${ blogName }</span>`
    let checkmarks = tumblrmart_accessories?.blue_checkmark_count
    if (checkmarks) {
     // skipping over the checkmarks code for now
    }
    return reblogHeader
}
```

So we're receiving the blogname, url, its active status, and the accessories (if any). In this function we are creating a link for the reblog header, adding the URL as the href value, and then creating the profile picture. 
Then we're conditionally applying an active class based on the status that we sent to determine display if a user was deactivated. 
After the reblog header is fully built out in this function, we are returning the reblogHeader element that we created. 


## Review 

A summary of how the reblog header gets added to the page, skipping the extra classes and just focusing on what's actually getting things on the page

1. We loop through each post in the posts array and set a variable for the npf object
```JS
for (const post of posts) {
    let npf = post.npf
```
2. Then we see if the npf information has a trail, and if it does, we'll start creating elements for each trail
```JS
 if (npf.trail) {
        npf.trail.map((trail, index) => {
            let header = document.createElement('div')
```

3. If the trail has a valid blog name, send the blog name's information, if not, we add just the broken blog's name with no link or extra styling

```JS
if (trail.blog) {
                header.append(createHeader(trail.blog.name, trail.blog.url, trail.blog.can_be_followed, trail.blog.tumblrmart_accessories))
            } else {
                let brokenBlog = document.createElement('span')
                brokenBlog.classList.add('broken-blog', 'usernames')
                brokenBlog.innerHTML = trail.broken_blog_name
                header.append(brokenBlog)
            }
```

4. For the trails that do have a valid blog url, we're calling the createHeader function and sending it the values that it is looking for 

```JS
function createHeader(blogName, blogURL, active, tumblrmart_accessories) {
```

And that function builds the reblog header element and returns it.

Most if not all of the content in the posts will be handled this way, just receiving different pieces of the information from the NPF variable, but I can cover more of them in the same level of detail.