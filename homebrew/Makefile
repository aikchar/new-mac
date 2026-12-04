.PHONY: warn
warn:
	@echo 'Run'
	@echo '    make install-homebrew'
	@echo '    make install-packages'

.PHONY: install-homebrew
install-homebrew:
	/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

.PHONY: install-packages
install-packages:
	brew install black
	brew install container
	brew install direnv
	brew install --cask font-hack
	brew install --cask font-jetbrains-mono
	brew install --cask font-sf-mono
	brew install --cask font-source-code-pro
	brew install fzf
	brew install gawk
	brew install git
	brew install go
	brew install gpg
	brew install jq
	brew install linode-cli
	brew install npm
	brew install opentofu
	brew install python3
	brew install rustup
	brew install swiftly
	brew install tree
	brew install uv
	brew install --cask visual-studio-code
	brew install xz
	brew install --cask zed

	brew install hugo
	brew tap dart-lang/dart
	brew trust --formula dart-lang/dart/dart
	brew trust --formula dart-lang/dart/dart-beta
	brew install sass/sass/sass

# 	brew install ansible
# 	brew install awscli
# 	brew install azure-cli
# 	brew install doctl
# 	brew install exercism
# 	brew install kubectx
# 	brew install kubernetes-cli
# 	brew install osc
# 	brew install rbtools
# 	brew install skopeo
# 	brew install tfenv
# 	brew install yq
