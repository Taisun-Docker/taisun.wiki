## Taisun ![Taisun](http://taisun.io/img/TaisunSmall.png)

http://taisun.io

  + [Launching a stack](#launching-a-stack)
  + [Destroying a stack](#destroying-a-stack)

The purpose of this document is to cover launching and removing a stack from the Taisun interface, if you are looking for a more in depth guide on what the stacks are please see development section [Templates](https://gitlab.com/thelamer/taisun/wikis/Development/Templates) . 

#### Launching a stack

For this example we will be launching NZBGet a usenet downloader. First thing we need to navigate to the "Browse Stacks" section of the "Stacks" tab in the Taisun interface: 

![](https://gitlab.com/thelamer/taisun/uploads/1889e74e10019156d0b4693cfc21590a/nzbget1.png)

After clicking on "Configure and Launch" we will be presented with a description and a form to fill out. 

When people create these Stack applications they take the time to write detailed instructions on what the variables being filled out are for, please take the time to at least skim through the description to get an understanding of the options in the form: 

![](https://gitlab.com/thelamer/taisun/uploads/049e7b88e32cd36450347dc2875705e1/nzbget2.png)

In this window you will see a series of options, fill them out as instructed in the description: 

![](https://gitlab.com/thelamer/taisun/uploads/ba7edb584a0448cdb1f9850e78916baa/nzbget3.png)

After clicking Create the Stack you made will be available in the "Running Stacks" Section of this tab and can be opened with the "Launch" button. 

#### Destroying a stack

On the "Running Stacks" tab there is a "Destroy Stack" button at the bottom of the page: 

![](https://gitlab.com/thelamer/taisun/uploads/7c17f4247e6bdbb2fe7f7cf0f0c6cb18/destroybutton.png)

Clicking on this will bring up a confirmation where you will need to type the name of your stack to destroy: 

![](https://gitlab.com/thelamer/taisun/uploads/e3d21048e79b4de32cd9b8db23d1c1aa/destoryform.png)

This will destroy all containers related to this stack. 