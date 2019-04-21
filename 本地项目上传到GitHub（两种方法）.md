# 方法一

_比如：本地有个项目hello-vue（并没有被git管理），GitHub上有个仓库vue-land，将本地的hello-vue项目上传到GitHub上的vue-land仓库。_
1. 进入Github首页，点击New repository新建一个项目，填写相应的仓库信息后点击create即可，如：vue-land；
2. 点击Clone or dowload会出现一个地址，copy这个地址备用（https://github.com/hairui1986sd/vue-land.git）；
3. 接下来就到本地操作了，首先右键你的项目（hello-vue），如果你之前安装git成功的话，右键会出现两个新选项，分别为Git Gui Here,Git Bash Here,这里我们选择Git Bash Here，此时会弹出一个选定到hello-vue目录下的命令窗口；
4. 接下来在命令窗口中输入如下代码（关键步骤），即把github上面的仓库克隆到本地

git clone https://github.com/hairui1986sd/vue-land.git

5. 这个步骤以后你的本地项目文件夹下面就会多出个文件夹，该文件夹名即为你github上面的项目名（vue-land），我们把本地项目文件夹下的所有文件（除了新多出的那个文件夹）都复制到那个新多出的文件夹下（下图选中的内容都复制到vue-land目录下）：
![](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-11.png)

6. 接着继续输入命令 cd vue-land，进入vue-land文件夹；接下来依次输入以下代码即可完成其他剩余操作：

`git add .        （注：别忘记后面的.，此操作是把Test文件夹下面的文件都添加进来）`

`git commit  -m  "提交信息"  （注：“提交信息”里面换成你需要，如“first commit”）`

`git push -u origin master   （注：此操作目的是把本地仓库push到github上面，此步骤需要你输入帐号和密码）`

到此，本地的hello-vue工程就已经上传到GitHub的vue-land仓库了。

# 方法二

比如： 本地有个版本库（git管理的文件夹），
1. 我们需要先创建一个本地的版本库（其实也就是一个文件夹）。你可以直接右击新建文件夹，也可以右击打开Git bash命令行窗口通过命令来创建。    现在通过命令行创建名为hello-vue的文件夹，并且进入这个文件夹；

2. 通过命令git init把这个文件夹变成Git可管理的仓库，这时你会发现hello-vue里面多了个.git文件夹，它是Git用来跟踪和管理版本库的。如果你看不到，是因为它默认是隐藏文件，那你就需要设置一下让隐藏文件可见；

3. 把你的本地项目粘贴到这个本地Git仓库里面（粘贴后你可以通过git status来查看你当前的状态），由于本地项目就是该目录（hello-vue），因此不用粘贴，然后通过git add把项目添加到仓库（或git add .把该目录下的所有文件添加到仓库，注意点是用空格隔开的）。在这个过程中你其实可以一直使用git status来查看你当前的状态。

4. 用git commit把项目提交到仓库。-m后面引号里面是本次提交的注释内容，这个可以不写，但最好写上，不然会报错，详情自行Google。 好了，我们本地Git仓库这边的工作做完了，下面就到了连接远程仓库（也就是连接Github）；

5. 在Github上创建一个Git仓库。你可以直接点New repository来创建，比如我创建了一个hello-vue的仓库；

6. 在Github上创建好Git仓库之后，就可以和本地仓库进行关联了，根据创建好的Git仓库页面的提示，可以在本地hello-vue仓库的命令行输入：$ git remote add origin https://github.com/hairui1986sd/hello-vue.git，注意origin后面加的是你Github上创建好的仓库的地址。
关联好之后我们就可以把本地库的所有内容推送到远程仓库（也就是Github）上了，通过：
$ git push -u origin master
由于新建的远程仓库是空的，所以要加上-u这个参数，等远程仓库里面有了内容之后，下次再从本地库上传内容的时候只需下面这样就可以了：
$ git push origin master 上传项目的过程可能需要等一段时间，过会再重新刷新你的Github页面进入刚才新建的那个仓库里面就会发现项目已经成功上传了。
至此就完成了将本地项目上传到Github的整个过程。

另外，这里有个坑需要注意一下，就是在上面5创建远程仓库的时候，如果你勾选了Initialize this repository with a README（就是创建仓库的时候自动给你创建一个README文件），那么到了6将本地仓库内容推送到远程仓库的时候就会报一个failed to push some refs to https://github.com/hairui1986sd/hello-vue.git的错。
这是由于你新创建的那个仓库里面的README文件不在本地仓库目录中，这时我们可以通过以下命令先将内容合并以下：

$ git pull --rebase origin master
       
这时你再push就能成功了。

# 总结

其实只需要进行下面几步就能把本地项目上传到Github

1、在本地创建一个版本库（即文件夹），通过git init把它变成Git仓库；

2、把项目复制到这个文件夹里面，再通过git add .把项目添加到仓库；

3、再通过git commit -m "注释内容"把项目提交到仓库；

4、在Github上设置好SSH密钥后，新建一个远程仓库，通过git remote add origin https://github.com/hairui1986sd/hello-vue.git将本地仓库和远程仓库进行关联；

5、最后通过git push -u origin master把本地仓库的项目推送到远程仓库（也就是Github）上；（若新建远程仓库的时候自动创建了README文件会报错，解决办法看上面）。








