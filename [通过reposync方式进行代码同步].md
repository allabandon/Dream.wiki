### 创建新仓库

[点击创建自己的仓库](https://github.com/new)

填入`Repository name`后点击最下方的`Create repository`即可完成创建



### 自己创建工作流

在创建完成页面点击`Actions`再点击`set up a workflow yourself`

![set_up_workflow](https://github.com/allabandon/Dream/blob/master/icon/set_up_workflow.png)

复制https://raw.githubusercontent.com/allabandon/MyActions/main/.github/workflows/repo-sync.yml 里面的代码

复制完毕后直接点击右上角的`Start commit`后直接`Commit new file`即可

![create_new_sync_yaml](https://github.com/allabandon/Dream/blob/master/icon/create_new_sync_yaml.png)

### 申请PAT

点击 GitHub [用户设置页面](https://github.com/settings) 最下方的`Developer setting` ，然后选择 [`Personal access tokens`(点击快捷到达指定页面)](https://github.com/settings/tokens/new) 来生成一个 token，把 `repo`和`workflow` 两部分勾上即可。

![new_access_token](https://github.com/allabandon/Dream/blob/master/icon/new_access_token.png)

点击最下面的创建按钮后，图示部分即为你的PAT(图示的已经删除了,仅为演示)，复制下来马上就要使用了

![your_new_token](https://github.com/allabandon/Dream/blob/master/icon/your_new_token.png)



### 填写PAT到Secrets

申请完毕后，在分支中点击`Settings`-`Secrets`-`New secret`

![new_repository_secret](https://github.com/allabandon/Dream/blob/master/icon/new_repository_secret.png)

`name`填`PAT`，`Value`填入上方申请到的PAT,保存即可

![set_sectet_pat](https://github.com/allabandon/Dream/blob/master/icon/set_sectet_pat.png)



### 手动触发一次代码同步

点击`Actions`,找到指定的脚本,按图示运行一次

![run_reposync_actions](https://github.com/allabandon/Dream/blob/master/icon/run_reposync_actions.png)

等待两分钟左右,能够发现代码全部同步过来了

![reposync_result](https://github.com/allabandon/Dream/blob/master/icon/reposync_result.png)

## Enjoy

操作到这一步,表示您已经全部完成了

剩下的去配置cookie等secrets就好啦