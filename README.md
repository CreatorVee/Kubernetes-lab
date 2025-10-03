  # 🧑‍💻 *KUBERNETES-LAB*

---

<img width="1532" height="470" alt="2025-10-03_15h55_08" src="https://github.com/user-attachments/assets/b17651ab-c510-4674-85da-3f7797ad4218" />

▶️  **Minikube Start – Deployed Minikube on my VM and started the Minikube cluster so it can manage Pods and other resources.**

---

<img width="590" height="170" alt="2025-10-03_15h48_06" src="https://github.com/user-attachments/assets/ac0684ff-ba40-446f-9f84-dbca488e770c" />

📊  **Minikube Status – Checked that the cluster is running properly and system is  healthy before use.**

---


<img width="964" height="118" alt="2025-10-03_15h53_09" src="https://github.com/user-attachments/assets/a62c17a3-f32d-4ace-863f-5d59a7901e83" />

🖥️  **Kubectl get nodes & Scaling – Shows one node (my VM) where apps run. Then scaled my Nginx deployment to 6 replicas so Kubernetes can replace Pods if one fails and handle more traffic if needed (practice for real world devops environement).**

---



<img width="688" height="184" alt="2025-10-03_15h53_17" src="https://github.com/user-attachments/assets/16f86a3e-caf5-4d5a-9205-702247433007" />

📦  **Kubectl Get Pods – Confirmed there are 6 pods running because I scaled replicas. This shows Kubernetes keeps backups ready.**



---



<img width="869" height="126" alt="2025-10-03_15h53_24" src="https://github.com/user-attachments/assets/43dd0ec3-d3c5-41b1-a6f5-303eb581b50e" />

🌐  **Kubectl Services –I exposed Nginx as a Service on NodePort 80 and accessed it in the browser. This is fine for local use, but in real DevOps you use LoadBalancers or Ingress for safer access.**

---


<img width="1659" height="879" alt="2025-10-03_16h17_43" src="https://github.com/user-attachments/assets/fb145ce1-6dae-4684-ba54-6a67f60bb85e" />

✅**THIS IS THE FINAL RESULT**-**I deployed Kubernetes locally, created an Nginx deployment (which pulled the Nginx Docker image), exposed it as a Service on NodePort 80, got the URL, and accessed it in the browser.**
