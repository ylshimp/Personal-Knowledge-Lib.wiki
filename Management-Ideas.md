1. 代码和文档版本管理可以用github/gitlab , 同时为了安全考虑，可以自己配置创建在私有服务器的git仓库。推荐一个GIT管理代码的思路供参考：https://nvie.com/posts/a-successful-git-branching-model/
2. 公司C++代码包的管理可以用Conan, 搭建artifactory私有仓库, 很好用的在线管理：公司项目需要，现需要将一些公用的工具、组件、封装至仓库，以提供于其他项目的使用。
案例：chu's blog - 从零开始的C++包管理器CONAN上手指南  ， conan一年使用总结
conan install - conan 1.32.1 documentation A successful Git branching model公司
<br>C++代码包的管理可以用Conan, 搭建artifactory私有仓库, 很好用的在线管理：公司项目需要，现需要将一些公用的工具、组件、封装至仓库，以提供于其他项目的使用。
案例：chu's blog - 从零开始的C++包管理器CONAN上手指南  ， conan一年使用总结
conan install - conan 1.32.1 documentation 
3. 任务发布可以用在线项目管理软件，比如asana（好像是20个账户，一年1000多欧元）, Wrike，Worktile，等，挑一种即可；任务发布的时候用文档描述清楚验收标准，可以简化版的MP版本； office365也不错的，功能齐全，估计就是价格比较贵一些。
<br>Project 软件可以用破解版，或者就用简单的开源版本 projectLIBRE
4. 初创小公司内部沟通的主页可以使用WIKI搭建，不过可能要注意一下权限管理，一般来说大家都能看见所有的文件。
5. 在团队组建之初就应该有成型的项目管理和团队管理架构，这样避免后来做变更浪费很多时间（如果开始没有项目管理思路和结构，建立和迁移要花很多时间），早期进去的人就能按部就班开始工作，最多是修修改改，不会伤筋动骨。