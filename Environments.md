# Environments

Blaze and Magma can be set to other environments than "prod", with the startup parameter

* `+magmaEnvironment "..."` 
* `+blazeEnvironment "..."` 

## List of possible values
`

	+magmaEnvironment "private"
	+-prod
	+-test
	+-test2
	+-pte
	+-preprod
	+-private
	
	+blazeEnvironment "test"
	+-prod
	+-test (infinite loop)
	
	(not working, but leftover)
	-dev
	-dev2
	-dev3
	-dev4
	-cert`