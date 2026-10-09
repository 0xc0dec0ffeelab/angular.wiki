建置容器image

minikube image build -p k8s-vbox -t angular-frontend:dev ./agapp

minikube image build -p k8s-vbox -t angular-backend:dev ./backend