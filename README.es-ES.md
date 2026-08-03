

# OneLiners
Comandos OneLiner que me han sido útiles en algunos escenarios


# Kubectl

## Obtener variables de entorno de todo el clúster

```bash
k get --all-namespaces all -o go-template='{{range .items}}{{if .spec.template}}{{$namespace := .metadata.namespace}}{{$instance := index .spec.template.metadata.labels "app.kubernetes.io/instance"}}{{if .spec.template.spec}}{{range .spec.template.spec.containers}}{{if .env}}{{range .env}}{{$namespace}}:{{$instance}}:{{.name}}={{.value}}{{"\n"}}{{end}}{{end}}{{end}}{{end}}{{end}}{{end}}' | sort | uniq > k8s.env
```

Sé que esto parece un poco complejo. Aquí está la versión multilínea de la plantilla go:

```go
{{range .items}}
  {{if .spec.template}}
    {{$namespace := .metadata.namespace}}
    {{$instance := index .spec.template.metadata.labels "app.kubernetes.io/instance"}}
    {{if .spec.template.spec}}
      {{range .spec.template.spec.containers}}
        {{if .env}}
          {{range .env}}
          {{$namespace}}:{{$instance}}:{{.name}}={{.value}}{{"\n"}}
          {{end}}
        {{end}}
      {{end}}
    {{end}}
  {{end}}
{{end}}
```

## Eliminar Pods expulsados (Evicted)

```bash
kubectl get pods --all-namespaces | grep Evicted | awk {'print $1" " $2'} | while read ln; do kubectl delete pod -n $ln; done
```

## Eliminar Pods en terminación (Terminating)

```bash
kubectl get pods --all-namespaces | grep Terminating | awk {'print $1" " $2'} | while read ln; do kubectl delete pod --grace-period=0 --force -n $ln; done
```

# JavaScript

## Desplazarse hasta el final de una página con carga diferida (lazy loaded)

```js
function scrollToBottom() {
    window.scrollTo(0, document.body.scrollHeight);
}

setInterval(scrollToBottom, 100)
```

# Nuget

## Instalador de múltiples paquetes en una sola línea

debes agregar esta función a tu `Profile.ps1` ([más información](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles))

```powershell
function nugetip ([Parameter(ValueFromRemainingArguments=$true)][string[]]$packages) {
    Foreach ($package in $packages) {
        install-package $package
    }
}
```

# Linux

## Imprimir todas las claves autorizadas para todos los usuarios

```bash
cat /etc/passwd | grep -Ev "^#" | cut -d: -f6 | xargs -I {} sh -c 'file={}/.ssh/authorized_keys; if [ -f $file ]; then echo -n {} && echo ":" && cat $file | grep . && echo; fi'
```

## Tiempo de solicitud HTTP

gracias a [esta página](https://netbeez.net/blog/http-transaction-timing-breakdown-with-curl/). Solo he agregado `http_code` a ella

```bash
curl -o /dev/null -s <url> -w "`date +%Y-%m-%dT%H:%M:%S`\ncode:          %{http_code}\nlookup:        %{time_namelookup}\nconnect:       %{time_connect}\nappconnect:    %{time_appconnect}\npretransfer:   %{time_pretransfer}\nredirect:      %{time_redirect}\nstarttransfer: %{time_starttransfer}\ntotal:         %{time_total}\n------------------------------\n"
```

## Mover volúmenes LVM entre hosts

### Requisitos

- acceso desde el host de origen a ambos hosts
- red estable en el host que ejecuta este script hacia el host de origen

puedes configurar ssh-agent, luego conectarte vía ssh a los hosts de origen y ejecutar este script

- debes completar las variables `target_host`, `lvm_group` y `lvm_name` antes de ejecutarlo (es rellenable y no un argumento, por lo que puedes verificarlo antes de ejecutarlo)

### El Script

ejecuta esto en el host de origen

```bash
#!/bin/sh

target_host=""
lvm_group=""
lvm_name=""

if [[ ! -z $target_host ]] && [[ ! -z $lvm_group ]] && [[ ! -z $lvm_name ]]; then
  lvm_path="/dev/$lvm_group/$lvm_name"
  lvm_size=$(lvs $lvm_path -o LV_SIZE --noheadings --units g | xargs)
  read -p "copying $lvm_path with size of $lvm_size to $target_host. is it ok? (y/n) " -n 1 -r
  echo # (optional) move to a new line
  if [[ $REPLY =~ ^[Yy]$ ]]; then
    echo "creating volume on target"
    ssh $target_host lvcreate -n $lvm_name $lvm_group -L $lvm_size
    echo "activating volume"
    lvchange -a y $lvm_path
    echo "moving volume to the target"
    dd if=$lvm_path bs=4M | ssh $target_host dd of=$lvm_path bs=4M
  fi
else
  echo "you must fill target_host, lvm_group, and lvm_name variables"
fi

```

### OSX

en OSX, `/etc/passwd` está incompleto. debes usar `dscacheutil -q user | grep dir | cut -d" " -f2` para obtener el directorio principal de los usuarios en su lugar. por lo tanto, en OSX el comando será este:


```bash
dscacheutil -q user | grep dir | cut -d" " -f2 | xargs -I {} sh -c 'file={}/.ssh/authorized_keys; if [ -f $file ]; then printf {} && echo ":" && cat $file | grep . && echo; fi'
```

# Ansible

## Descargar Docker Compose

agrégalo a la sección `tasks` de tu playbook de ansible o a las tareas de tu rol

```ansible
- name: install docker-compose
  get_url:
    dest: /usr/local/bin/docker-compose
    url: https://github.com/docker/compose/releases/latest/download/docker-compose-{{ansible_system}}-{{ansible_userspace_architecture}}
    mode: 755
- name: bash completion
  get_url:
    dest: /etc/bash_completion.d/docker-compose
    url: https://raw.githubusercontent.com/docker/compose/master/contrib/completion/bash/docker-compose
    mode: 755
```

# OpenNebula

## Estadísticas de RAM, CPU, HDD y ubicación de VMs en CSV

sunstone no incluye ram, cpu y hdd en la página de lista y lo necesitaba para estadísticas detalladas de hosts, así que aquí está. 

### Herramientas Requeridas

- acceso a onevm
- jq
  ```bash
  sudo wget https://github.com/stedolan/jq/releases/download/jq-1.6/jq-linux64 -O /usr/local/bin/jq
  sudo chmod +x /usr/local/bin/jq
  ```
- yq
  ```bash
  pip install yq
  ```

### El Script

```bash
#!/bin/bash

set -e

echo "downloading vm info"
for id in `onevm list | cut -d' ' -f4 | grep .`; do 
  onevm show $id --xml > $id.xml; 
done
echo "merging vm infos"
echo "<VMS>" > vms
cat *.xml >> vms
echo "</VMS>" >> vms
rm *.xml
echo "extracting stats"
cat vms | xq '[.VMS.VM[] | { id: .ID, name: .NAME, cpu: (.TEMPLATE.CPU | tonumber), memory: ((.TEMPLATE.MEMORY | tonumber) / 1024), disk: ((.TEMPLATE.DISK.SIZE | tonumber) / 1024), hostname: (.HISTORY_RECORDS.HISTORY | if type != "array" then [.] else . end | last).HOSTNAME}]' > data.json
rm vms
cat data.json | jq -r '(.[0] | keys_unsorted) as $keys | $keys, map([.[ $keys[] ]])[] | @csv' > data.csv
rm data.json
```
