# Creación y uso de un volumen con Azure Blob Storage en Azure Kubernetes Service (AKS)
## Objetivo
Explorar y comprender la integración de los contenedores de blobs de Azure con AKS utilizando los controladores de blobs de CSI proporcionados como parte del complemento de AKS

## Prerrequisitos

Habilitación del controlador CSI en un clúster de AKS nuevo o existente: https://learn.microsoft.com/es-mx/azure/aks/azure-blob-csi?tabs=NFS#before-you-begin

`az aks create --enable-blob-driver -n myAKSCluster -g myResourceGroup`

`az aks update --enable-blob-driver -n myAKSCluster -g myResourceGroup`