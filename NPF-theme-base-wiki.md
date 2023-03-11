Before going into any of this, I highly recommend looking at the [already existent official NPF documentation](https://github.com/tumblr/docs/blob/master/npf-spec.md)

This is intended for anyone who might find the official one overwhelming and need a more visual example of it being used in a theme. It will also be specific to my base to explain how I constructed everything. 

# Getting started

Like the official documentation states, the `{NPF}` variable gives us a JSON object representation of a post. This gives us access to a lot more information than the original theme documentation gave us, including access to new/future features. 

I started off by making an array called Posts and then uses the `{block:Posts}{/Block:Posts}` block to push the new information to the array.
The reason I did it this way is because the post block is used to render each post on the page.
This means for post 1, it's going to push an object that includes the id, note count,  NPF variable, etc, for that post. And it will do that for each post on the page. 

The NPF variable itself only gives us information about the post _content_. This means we get the original content, trails + blog information for the posts in those trails, and text formatting/layouts. Anything else, like note count or tags, is not there, so I'm adding them into the object for the post. 

Here is a simple example of this with only the id, note count, permalink, and NPF variable

```JS
 {block:Posts}
    posts.push({
        id: `{PostID}`, 
        {block:NoteCount}
        noteCount: `{NoteCountWithLabel}`, 
        {/block:NoteCount}
        permalink: `{Permalink}`,
        npf: {NPF}
    })
 {/block:Posts}
```
If we were to add `console.log(posts)` to our code and go to the blog page, it should look something like this in the dev tools

![image](https://user-images.githubusercontent.com/35387318/224510293-5ed2c3da-ccb3-44fc-8f04-c46dbdbc3440.png)

And if we expand one of those post objects, we can see all of the things we listed above

![image](https://user-images.githubusercontent.com/35387318/224510304-090862ec-b42f-45d5-9fb2-8108338fd555.png)




So how do we get all of that information and put it on the page? 
There's a few steps 
1. We need to separate this array so we can construct each individual post
2. We're going to take the data and give it proper containers, classes, etc, and append that to the post we created
3. We need to append the post to the post container

```
for (const post of posts)

