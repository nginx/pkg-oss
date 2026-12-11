# grpc-proto

include $(dir $(abspath $(lastword $(MAKEFILE_LIST))))/version
GRPC_PROTO_URL := $(GITHUB)/grpc/grpc-proto/archive/$(GRPC_PROTO_VERSION).tar.gz

PKGS += grpc-proto

$(TARBALLS)/grpc-proto-$(GRPC_PROTO_VERSION).tar.gz:
	$(call download_pkg,$(GRPC_PROTO_URL),grpc-proto)

.sum-grpc-proto: grpc-proto-$(GRPC_PROTO_VERSION).tar.gz

grpc-proto: grpc-proto-$(GRPC_PROTO_VERSION).tar.gz .sum-grpc-proto
	$(UNPACK)
	$(MOVE)

