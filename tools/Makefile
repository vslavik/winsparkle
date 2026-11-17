ED25519 = ../3rdparty/ed25519/src
INCLUDES = -I../include -I../src -I$(ED25519) -I../3rdparty/argparse/include
SODIUM_CFLAGS := $(shell pkg-config --cflags libsodium)
SODIUM_LIBS := $(shell pkg-config --libs libsodium)
OBJECTS = winsparkle-tool.o fe.o ge.o keypair.o sc.o seed.o sha512.o sign.o verify.o

CFLAGS ?= -O2
CXXFLAGS ?= -O2

winsparkle-tool: $(OBJECTS)
	$(CXX) $(LDFLAGS) -o $@ $(OBJECTS) $(SODIUM_LIBS) $(LDLIBS)

winsparkle-tool.o: winsparkle-tool.cpp
	$(CXX) $(CPPFLAGS) $(INCLUDES) $(SODIUM_CFLAGS) $(CXXFLAGS) -std=c++17 -MMD -MP -c $< -o $@

%.o: $(ED25519)/%.c
	$(CC) $(CPPFLAGS) $(CFLAGS) -MMD -MP -c $< -o $@

.PHONY: clean
clean:
	$(RM) winsparkle-tool $(OBJECTS) $(OBJECTS:.o=.d)

-include $(OBJECTS:.o=.d)
