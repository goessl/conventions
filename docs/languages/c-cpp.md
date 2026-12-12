# C/C++

!!! note "Incomplete"

    No C/C++ project analysed yet, only the C extension of the [templates](../templates.md).
    TODO: Analyse a CodeBlocks project.

## Version

- C++: **C++20**.
- C: TODO.

## Project

- [Code::Blocks](https://www.codeblocks.org/) projects.
- TODO: Project setup (compiler, flags, build targets, folders).

## Style

General [formatting](../general/formatting.md) applies (`if(`, braces, operator spacing, three blank lines).
Additionally, from the CPython extension template
(close to CPython's [PEP 7](https://peps.python.org/pep-0007/)):

- Function definitions: return type on its own line, opening brace on its own line.
- Pointer star at the type: `PyObject* a;`.
- Designated initialisers for structs.
- Flags combined without spaces: `METH_VARARGS|METH_KEYWORDS`.

```c
#define PY_SSIZE_T_CLEAN
#include <Python.h>



static PyObject*
foo(PyObject* self, PyObject* args, PyObject* kwargs)
{
    PyObject* a;
    PyObject* b;
    static const char* kwlist[] = {"a", "b", NULL};
    if(!PyArg_ParseTupleAndKeywords(args, kwargs, "OO:foo", kwlist, &a, &b)) {
        return NULL;
    }
    
    return PyNumber_Add(a, b);
}



static PyMethodDef name_methods[] = {
    {"foo", foo, METH_VARARGS|METH_KEYWORDS, foo_doc},
    {NULL, NULL, 0, NULL} //sentinel
};

static PyModuleDef namemodule = {
    .m_base = PyModuleDef_HEAD_INIT,
    .m_name = "name._name",
    .m_doc = name_doc,
    .m_size = 0,
    .m_methods = name_methods
};
```
