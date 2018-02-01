_This file defines the NetworkConnection class._
_This object can be instantiated in order to_
_create a connection to one or multiple management_
_servers or mesh networks._


# class NetworkConnection:

**Variables:**

s = None

conn_hostname = ""

conn_port = ""

**Functions:**

def __init__(self, url, port):

def gen_path(self):

def lib_check(self):

def get_url(self):

def set_url(self, url):

def get_port(self):

def set_port(self, port):


# class MeshConnection(NetworkConnection)
> This class is a wrapper around NetworkConnection that optimizes it for receiving data from clients.

def init_conn(self):

def listen(self):

def recieve_object(self, conn):

def req_update(self, node):
    

# class WebConnection(NetworkConnection):
> This class is a wrapper around NetworkConnection that optimizes it for transmitting data to a server.

def init_conn(self):

def check_in(self):

def req_new_lot_id(self):

def register_lot(self, host):

def transmit_bytes(self, data):

def transmit_object(self, data):