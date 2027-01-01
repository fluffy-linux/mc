SUBDIRS = helpers
DIST_SUBDIRS = helpers

# Where extfs looks for helpers, each directory with an extfs.d: a search path
# in which a component "*" stands for every package.
extfs_dirs = $(libexecdir)/@PACKAGE@

AM_CPPFLAGS = -DEXTFS_DIRS=\""$(extfs_dirs)"\" \
	-DLIBEXECDIR=\""$(libexecdir)/@PACKAGE@/"\" \
	$(GLIB_CFLAGS) \
	-I$(top_srcdir)

noinst_LTLIBRARIES = libvfs-extfs.la

libvfs_extfs_la_SOURCES = \
	extfs.c extfs.h
