<details><summary>Terraform with Statping Docker Image</summary>
<p>

```terraform
provider "docker" {
  host = "tcp://127.0.0.1:2376/"
}

# Create a container
resource "docker_container" "statping" {
  image = "${docker_image.statping.latest}"
  name  = "statping"
}

resource "docker_image" "statping" {
  name = "statping:latest"
}
```

</p>
</details>