project('nurt', 'd', version: '1.0.0', meson_version: '>=1.4.0')

# Helpful information about the D compiler.
dc_name = meson.get_compiler('d').cmd_array()[0]
dc_target = target_machine.cpu()

# NuRT modifies the default compiler configuration, as such the following
# code sets the configurations to use, as well as disables phobos linking.
dc_configs = []
if dc_name == 'nmc'
	dc_configs += files('nmc_config/55-wasm32.conf')[0].full_path()
	dc_configs += files('nmc_config/55-posix.conf')[0].full_path()
elif dc_name == 'ldc2'
	dc_configs += files('ldc_config/55-wasm32.conf')[0].full_path()
	dc_configs += files('ldc_config/55-posix.conf')[0].full_path()
else
	error('Unsupported compiler ' + dc_name + '!')
endif

add_project_link_arguments('--link-defaultlib-shared=false', language: 'd')
add_project_arguments('--defaultlib=', language: 'd')
foreach cfg : dc_configs
	add_project_arguments('--conf='+cfg, language: 'd')
endforeach

# NuMem is required for functionality.
numem_dep = dependency('numem', fallback: ['numem', 'numem_dep'], required: true)

# numem sources.
nurt_inc = include_directories('source/')
nurt_src = files(
	'source/core/internal/array/nurt.d',
	'source/core/internal/util/array.d',
	'source/core/internal/cast_.d',
	'source/core/internal/entrypoint.d',
	'source/core/internal/exception.d',
	'source/core/internal/hash.d',
	'source/core/internal/switch_.d',
	'source/core/internal/utils.d',
	'source/core/attribute.di',
	'source/core/bitop.d',
	'source/core/exception.d',
	'source/core/math.d',
	'source/core/simd.d',

	'source/rt/deh/deh.d',
	'source/rt/deh/dwarf.d',
	'source/rt/deh/gnu.d',
	'source/rt/deh/win32.d',
	'source/rt/cast_.d',
	'source/rt/cmp.d',
	'source/rt/critical_.d',
	'source/rt/dmain.d',
	'source/rt/finalizer.d',
	'source/rt/init_.d',
	'source/rt/invariant_.d',
	'source/rt/lifetime.d',
	'source/rt/sections.d',

	'source/object.d',
)

# Build
nurt_lib = static_library(
	'nurt',
	nurt_src,
	implicit_include_directories: false,
	include_directories: nurt_inc,
	d_module_versions: ['USE_NURT'],
	dependencies: [numem_dep],
	install: not meson.is_subproject(),
)
nurt_dep = declare_dependency(
	include_directories: nurt_inc, 
	link_with: nurt_lib,
	d_module_versions: ['USE_NURT'],
	variables: { 'dc_configs': ';'.join(dc_configs) }
)

# Installation.
if not meson.is_subproject()
	pkgc = import('pkgconfig')
	pkgc.generate(
		name: 'nurt',
		libraries: [nurt_lib],
		subdirs: 'd/nurt',
		version: meson.project_version(),
		description: 'NuRT',
	)
	install_subdir('source/', install_dir: 'include/d/nurt/')
endif