首先，使用UI界面创建EKS cluster
或者使用yaml文件创建cluster
https://aws.amazon.com/cn/blogs/china/in-depth-analysis-and-research-on-service-and-ingress-in-amazon-eks/

下载amazon的kubectl

    curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.21.2/2021-07-05/bin/darwin/amd64/kubectl
    chmod +x ./kubectl
    mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH
    kubectl version --short --client

下载aws cli

    curl "https://s3.amazonaws.com/aws-cli/awscli-bundle.zip" -o "awscli-bundle.zip"
    unzip awscli-bundle.zip
    sudo /usr/local/bin/python3.7 awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
    aws --version

Configure credentials 使用用户security credentials的Access keys for CLI, SDK, & API access所创建的access key

    aws configure

查看集群信息

    aws eks --region ap-northeast-1 describe-cluster --name pulsar-cluster-1

查看集群创建status

    aws eks --region ap-northeast-1 describe-cluster --name pulsar-cluster-1 --query cluster.status

更新kubeconfig的context

    aws eks --region ap-northeast-1 update-kubeconfig --name pulsar-cluster-1

接下来就可以使用kubectl的命令来查看集群信息

    kubectl get pods

然后可以在cluster里创建node group，使用以下命令查看node创建情况

    kubectl get nodes --watch