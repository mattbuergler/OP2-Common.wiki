```python
  code('#ifndef MAX_CONST_SIZE')
  code('#define MAX_CONST_SIZE 128')
  code('#endif')
  code('')

  for nc in range (0,len(consts)):
    if consts[nc]['dim']==1:
      code('__constant__ '+consts[nc]['type'][1:-1]+' '+consts[nc]['name']+'_cuda;')
    else:
      if consts[nc]['dim'].isdigit() and int(consts[nc]['dim']) > 0:
        num = str(consts[nc]['dim'])
      else:
        num = 'MAX_CONST_SIZE'

      code('__constant__ '+consts[nc]['type'][1:-1]+' '+consts[nc]['name']+'_cuda['+num+'];')
  code('')

  for nc in range(0,len(consts)):
    code('')
    code('void op_decl_const_'+consts[nc]['name']+'(int dim, char const *type,')
    code('                       '+consts[nc]['type'][1:-1]+' *dat){')
    depth = depth + 2
    code('if (!OP_hybrid_gpu) return;')
    if not consts[nc]['dim'] or int(consts[nc]['dim']) > 1:
      IF('dim*sizeof('+consts[nc]['type'][1:-1]+')>MAX_CONST_SIZE')
      code('printf("error: MAX_CONST_SIZE not big enough\\n"); exit(1);')
      ENDIF()
    code('cutilSafeCall(cudaMemcpyToSymbol('+consts[nc]['name']+'_cuda, dat, dim*sizeof('+consts[nc]['type'][1:-1]+')));')
    depth = depth - 2
    code('}')
```