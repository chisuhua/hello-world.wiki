 from enum import Enum
  from collections import namedtuple
  import pdb
  from jinja2 import Template
 
  MAX_SREG_NUM = 255
  MAX_USER_SREG_NUM = 220
  MAX_VREG_NUM = 255
 
  class SpecialREG(Enum):
      SREG_VCC = 0xdf
      SREG_TREG0  = 0xe0
      SREG_TREG15 = 0xef
      HWREG_EMSK  = 0xf0
      HWREG_SCC   = 0xf1
      HWREG_X0    = 0xf2
      HWREG_MODE  = 0xf3
      HWREG_STATUS = 0xf4
      HWREG_VCB   = 0xf5
      LTID        = 0xfe
      ISREG       = 0xff
      IVREG       = 0xff
 
  #SpecialRegAlias = {"vcc":SREG_VCC}
 


  class Scope:
      def getScopeName(self):
          pass

      def getEnclosingScope(self):
          pass

      def define(self, sym):
          pass

      def resolve(self, name):         pass

  class MemSpace:
      MaxGlobalSize = 1000
      MaxSharedSize = 1000
      class KindEnum(Enum):
          INVALID = 0
          GLOBAL = 1
          SHARED = 2
    def __init__(self, string):
          self.kind = MemSpace.KindEnum.INVALID
          if string.startswith("."):
              string = string[1:]
          if string == "global":
              self.kind = MemSpace.KindEnum.GLOBAL
              self.name = "global"
          elif string == "shared":
              self.kind = MemSpace.KindEnum.SHARED
              self.name = "shared"
          else:
              assert("dont't know the space {}".format(string))

      def getMaxSize(self):
          if self.name == "global":
              return MemSpace.MaxGlobalSize
          elif self.name == "shared":
              return MemSpace.MaxSharedSize
 
 
  class DataType:
      class TypeEnum(Enum):
          DT_INT8   = 0
          DT_UINT8  = 1
          DT_INT16  = 2
          DT_UINT16 = 3
          DT_INT32  = 4
          DT_UINT32 = 5
          DT_FP16   = 6
          DT_BF16   = 7
          DT_TF32   = 8
        DT_FP32   = 9
          DT_B16    = 10
          DT_B32    = 11
          DT_I16x2  = 12
          DT_U16x2  = 13
          DT_B16x2  = 14
          DT_FP16x2 = 15
          DT_BF16x2 = 16
          DT_INT64  = 17
          DT_UINT64 = 18
          DT_B64    = 19
          DT_MAX    = 99
      class TypeKind(Enum):
          INT = 0
          FLOAT = 0

    Dtype = namedtuple('Dtype', ['name', 'dtype_enum', 'size', 'dtype_kind', 'signed'])
      dtype= {}
      dtype["i8"] = Dtype("i8", TypeEnum.DT_INT8, 1, TypeKind.INT, True);
      dtype["u8"] = Dtype("u8", TypeEnum.DT_UINT8, 1, TypeKind.INT, False);
      dtype["i16"] = Dtype("u16", TypeEnum.DT_INT16, 2, TypeKind.INT, True);
      dtype["u16"] = Dtype("u16", TypeEnum.DT_UINT16, 2, TypeKind.INT, False);
      dtype["i32"] = Dtype("i32", TypeEnum.DT_INT32, 4, TypeKind.INT, True);
      dtype["u32"] = Dtype("u32", TypeEnum.DT_UINT32, 4, TypeKind.INT, False);
      dtype["i64"] = Dtype("i64", TypeEnum.DT_INT64, 8, TypeKind.INT, True);
      dtype["u64"] = Dtype("u64", TypeEnum.DT_UINT64, 8, TypeKind.INT, False);
      dtype["f16"] = Dtype("f16", TypeEnum.DT_FP16, 2, TypeKind.FLOAT, None);
      dtype["bf16"] = Dtype("bf16", TypeEnum.DT_BF16, 2, TypeKind.FLOAT, None);
      dtype["f32"] = Dtype("f32", TypeEnum.DT_FP32, 4, TypeKind.FLOAT, None);
      dtype["tf32"] = Dtype("tf32", TypeEnum.DT_TF32, 4, TypeKind.FLOAT, None);
      dtype["b16"] = Dtype("b16", TypeEnum.DT_B16, 2, TypeKind.INT, None);
      dtype["b32"] = Dtype("b32", TypeEnum.DT_B32, 4, TypeKind.INT, None);
      dtype["b64"] = Dtype("b64", TypeEnum.DT_B64, 8, TypeKind.INT, None);
      dtype["i16x2"] = Dtype("i16x2", TypeEnum.DT_I16x2, 4, TypeKind.INT, True);
      dtype["u16x2"] = Dtype("u16x2", TypeEnum.DT_U16x2, 4, TypeKind.INT, False);
      dtype["b16x2"] = Dtype("b16x2", TypeEnum.DT_B16x2, 4, TypeKind.INT, None);
      dtype["fp16x2"] = Dtype("fp16x2", TypeEnum.DT_FP16x2, 4, TypeKind.FLOAT, None);
      dtype["bf16x2"] = Dtype("bf16x2", TypeEnum.DT_BF16x2, 4, TypeKind.FLOAT, None);
      dtype["ptr"] = Dtype("ptr", TypeEnum.DT_UINT64, 8, TypeKind.INT, None);
     def __init__(self, string):
          self.is_ptr = False
          self.data_type = None
          if string.endswith("*"):
              string = string[:-1]
              self.is_ptr = True
          if string.startswith("."):
              string = string[1:]
          if string in DataType.dtype:
              self.data_type = DataType.dtype[string]
          else:
              assert("Invalid Datatype " + string)
 
      def getSize(self):
          return self.data_type.size
 
      def isSignedInt(self):
          if self.data_type.dtype_kind is DataType.TypeKind.INT and self.data_type.signed is True:
              return True
          return False
 
      def isUnSignedInt(self):
          if self.data_type.dtype_kind is DataType.TypeKind.INT and self.data_type.signed is False:
              return True
          return False
 
      def isInt(self):
          if self.data_type.dtype_kind is DataType.TypeKind.INT:
              return True
 
      def isFloat(self):
          if self.data_type.dtype_kind is DataType.TypeKind.FLOAT:
              return True

    def isPointer(self):
          return self.is_ptr
class Symbol:
      class TypeEnum(Enum):
          INVALID   = 0
          LABEL = 1
          KERNEL = 2
          FUNC = 3
          VAR = 4
          REG = 5

      class RegEnum(Enum):
          REG_DST = 0
          REG_SRC0 = 1
          REG_SRC1 = 2
          REG_SRC2 = 3
          REG_SRC3 = 4

      def __init__(self, name='', stype=TypeEnum.INVALID):
          self.name = name
          self.type = stype
          self.scope = None
 
      def __str__(self):
          if self.type != Symbol.TypeEnum.INVALID:
              return '<'+self.name+':'+self.type.name+'>'
          else:
              return self.name


  class BaseScope(Scope):
      def __init__(self, scope: Scope):
          self.enclosingScope = scope
          self.symbols = {}

      def resolve(self, name):
          s = self.symbols.get(name)
          if s is not None:
              return s
          if self.enclosingScope is not None:
              return self.enclosingScope.resolve(name)
          return None
     def define(self, sym: Symbol):
          self.symbols[sym.name] = sym

      def getEnclosingScope(self):
          return self.enclosingScope

      def __str__(self):
          buf = self.getScopeName() + ' : ' + list(self.symbols.keys()).__str__()
          return buf

 lass GlobalScope(BaseScope):
      def __init__(self, scope):
          super().__init__(scope)

      def getScopeName(self):
          return 'globals'


  class LocalScope(BaseScope):
      def __init__(self, parent):
          super().__init__(parent)

      def getScopeName(self):
          return 'locals'


  class FunctionSymbol(Symbol, Scope):
      def __init__(self, name='', stype=Symbol.TypeEnum.KERNEL, scope=None):
          super().__init__(name, stype)
          self.enclosingScope = scope
          self.arguments = {}

      def resolve(self, name):
          s = self.arguments.get(name)
          if s is not None:
              return s
          if self.enclosingScope is not None:
              return self.enclosingScope.resolve(name)
          return None
     def define(self, sym: Symbol):
          self.arguments[sym.name] = sym
          sym.scope = self

      def getEnclosingScope(self):
          return self.enclosingScope

      def getScopeName(self):
          return self.name

      def __str__(self):
          buf = "function "
          buf += super().__str__()
          buf += " : "
          for par in self.arguments.values():
              buf += par.__str__() + ';'
          return buf


  class VariableSymbol(Symbol):
      class RelocType(Enum):
          Normal         = 0
          RelBranch      = 1
          SavePC         = 2
          PCRel32        = 3
          PCRel32Lo      = 4
          PCRel32Hi      = 5
          Rel32Lo        = 6
          Rel32Hi        = 7

    def __init__(self, name):
          super().__init__(name, Symbol.TypeEnum.VAR)
          func_name = ""

  class Reg(VariableSymbol):
      class RegType(Enum):
          Scalar         = 0
          Vector         = 1
     def __init__(self, reg_str):
          self.is_neg = False
          self.reg_name = None
          self.idx = None
          self.end_idx = None
          start_pos = 0
          if reg_str[0] is '-' or reg_str[0] is '!':
              self.is_neg = True
              start_pos = 1
          reg_str = reg_str[start_pos:]
          super().__init__(reg_str)
          idx_pos = reg_str.find("[")
          if idx_pos > 0:
              colon_pos = reg_str.find(":")
              end_idx_pos = reg_str.find("]")
              self.reg_name = reg_str[0:idx_pos]
              self.idx = int(reg_str[idx_pos+1:colon_pos])
              self.end_idx = int(reg_str[colon_pos+1:end_idx_pos])
          else:
              # here we assume reg name is s|vr or s|vreg
              if reg_str[2].isdigit():
                  idx_pos = 2
              elif reg_str[4].isdigit():
                  idx_pos = 4
              else:
                  assert("Invalid Reg str")
              self.reg_name = reg_str[0:idx_pos]
              self.idx = int(reg_str[idx_pos:])
 _            self.end_idx = self.idx
          if reg_str[0] is "s":
              self.rtype = Reg.RegType.Scalar
          elif reg_str[0] is "v":
              self.rtype = Reg.RegType.Vector
          else:
              assert("invalid reg name")

          self.alias = None
          self.reloc_type = VariableSymbol.RelocType.Normal
     def __str__(self):
          if self.end_idx is not None:
              return "{}[{}:{}]".format( "sreg" if self.rtype is Reg.RegType.Scalar else "vreg", self.idx, self.end_idx)
          else:
              return "{}{}".format( "sreg" if self.rtype is Reg.RegType.Scalar else "vreg", self.idx)

 lass LabelSymbol(Symbol):
      def __init__(self, name):
          super().__init__(name, Symbol.TypeEnum.LABEL)
          self.instr = None
 
      def addInstr(self, instr):
          self.instr = instr
 
  class KernelSymbol(Symbol):
      def __init__(self, name):
          super().__init__(name, Symbol.TypeEnum.KERNEL)
 
  class ArgSymbol(Symbol):
      class Kind(Enum):
          GLOBAL_PTR      = 0
          GLOBAL_VALUE    = 1
          SREG_PTR        = 2
          SREG_VALUE      = 3
          HIDDEN_GM_BASE  = 4  # base ptr for global data
          HIDDEN_KM_BASE  = 5  # base ptr for kernel args in global memory
          HIDDEN_PM_BASE  = 6  # base ptr for stack
          HIDDEN_PM_SIZE  = 7  # stack size per thread in bytes
          INVALID_ARG_VALUE_KIND = 0xff
 
      def __init__(self, name):
          super().__init__(name)
          self.offset = 0
          self.size = 0
          self.kind = ArgSymbol.Kind.SREG_VALUE
class InstrField:
      class TypeEnum(Enum):
          UINT = 0
          INT = 1
          STRUCT = 2
          UNION = 3
 
      def __init__(self, name="", type=TypeEnum.UINT):
          self.name = name
          self.msb = 0
          self.lsb = 0
          self.type =  TypeEnum.UINT
          self.child = []

 lass Instr:
      def __init__(self, name=''):
          #super().__init__(name)
          self.opcode = None
          #self.has_imm = False
          self.imm = None
          self.lop_imm = None
          self.stride_imm = 0
          self.branch_cond = 0
          self.pos = 0
          self.flags = {}
          self.encoded_inst = 0
          self.is_encoded = False
          self.fmt_dst = 0
          self.fmt_src = 0
          self.stride_pos = 0
          self.regs = []
          self.operands = []
          self.dst_reg = None
          self.name = name       # in fact it is line number
          self.instr_str = None
          self.func_name = None
          print("[instr create info] create instr with op {}".format(name))
     def addOperand(self, operand):
          if (isinstance(operand, int)):
              self.setImm(operand)
          self.operands.append(operand)

      def addReg(self, reg: Reg):
          if self.dst_reg is None:
              self.dst_reg = reg
          self.regs.append(reg)
          self.addOperand(reg)
 
      def setImm(self, imm):
          self.imm = imm
 
      def setLopImm(self, lop_imm):
          self.lop_imm = lop_imm
 
      def setStrideImm(self, stride_imm):
          self.stride_imm = stride_imm
 
      def setFlag(self, *name):
          for n in name:
              self.flags[n] = True
 
      def getFlag(self, name):
          if name in flags:
              return self.flags[name];
          else:
              return False

      def getInputDataType(self):
          pass
 
      def genInstrAsm(self, f):
          f.write("{}\n".format(self))
  def __str__(self):
          if self.instr_str is not None:
              return self.instr_str
          instr_str = self.opcode + " "
          #if self.dst_reg is not None:
          #    instr_str += self.dst_reg.__str__()
          for operand in self.operands:
              #if isinstance(operand, Reg):
              instr_str += " " + format(operand.__str__())
          return instr_str
 

      @classmethod
      def visitSubClass(cls, visit_type, f):
          #pdb.set_trace()
          #print("visit {}".format(__class__()))
          for subcls in __class__.__subclasses__():
              print("{} visit {}".format(cls.__name__, subcls.__name__))
              subcls.visitSubClass(visit_type, f)

      def genInstrDef(self, visit_type, f):
 _        f.write("\n// genInstrDef for {}".format(self.__class__.__name__))
 
 

  class InstrValu(Instr):
      def __init__(self, name=''):
          super().__init__(name)
 
      @classmethod
      def visitSubClass(cls, visit_type, f):
          for subcls in __class__.__subclasses__():
              sub = subcls()
              print("{} visit {}".format(cls.__name__, subcls.__name__))
              sub.genInstrDef(visit_type, f)
class InstrSalu(Instr):
      class OpcodeEnum(Enum):
          s_mov_b32 = 0x60
 
      def imm_src0():
          pass

      def __init__(self, name=''):
 _        super().__init__(name)

      @classmethod
      def visitSubClass(cls, visit_type, f):
          for subcls in __class__.__subclasses__():
              print("{} visit {}".format(cls.__name__, subcls.__name__))
              sub = subcls()
              sub.genInstrDef(visit_type, f)
 lass InstrCnvt(Instr):
      def __init__(self, name=''):
          super().__init__(name)

      @classmethod
      def visitSubClass(cls, visit_type, f):
          for subcls in __class__.__subclasses__():
              print("{} visit {}".format(cls.__name__, subcls.__name__))
              sub = subcls()
              sub.genInstrDef(visit_type, f)
 
class InstrSaluControl(Instr):
      def __init__(self, name=''):
          super().__init__(name)
 
      @classmethod
      def visitSubClass(cls, visit_type, f):
          for subcls in __class__.__subclasses__():
              print("{} visit {}".format(cls.__name__, subcls.__name__))
              sub = subcls()
              sub.genInstrDef(visit_type, f)

  class InstrSmem(Instr):
      def __init__(self, name=''):
          super().__init__(name)

      @classmethod
      def visitSubClass(cls, visit_type, f):
          for subcls in __class__.__subclasses__():
              sub = subcls()
              print("{} visit {}".format(cls.__name__, subcls.__name__))
              sub.genInstrDef(visit_type, f)
 
 
  class InstrSMEM_OP(InstrSmem):
      class OpcodeEnum(Enum):
          OPCODE_SMEM_ATM_ADD_U32         = 0xC0
          OPCODE_SMEM_ATM_ADD_I32         = 0xC1
          OPCODE_SMEM_ATM_ADD_F32         = 0xC2
          OPCODE_SMEM_ATM_MIN_U32         = 0xC8


    def __init__(self, name=''):
          super().__init__(name)

      def imm_src0():
          pass
     def genInstrDef(self, visit_type, f):
          instr_field = """
  struct {{instr_name}} {
    union {
};
  """
          instr = """
          std::make_shared<{{instr_name}}>({{opcode}}, )
 
  """

  class InstrVmem(Instr):
      def __init__(self, name=''):
          super().__init__(name)

      @classmethod
      def visitSubClass(cls, visit_type, f):
          for subcls in __class__.__subclasses__():
              sub = subcls()
              print("{} visit {}".format(cls.__name__, subcls.__name__))
              sub.genInstrDef(visit_type, f)

 lass InstrVMEM_OP(InstrVmem):
      class OpcodeEnum(Enum):
          OPCODE_VMEM_ATM_ADD_U32         = 0x300,
          OPCODE_VMEM_ATM_ADD_I32         = 0x301,
          OPCODE_VMEM_ATM_ADD_F32         = 0x302,
          OPCODE_VMEM_ATM_MIN_U32         = 0x308,
          OPCODE_VMEM_ATM_MIN_I32         = 0x309,
          OPCODE_VMEM_ATM_MIN_F32         = 0x30A,
          OPCODE_VMEM_ATM_MAX_U32         = 0x310,
          OPCODE_VMEM_ATM_MAX_I32         = 0x311,
          OPCODE_VMEM_ATM_MAX_F32         = 0x312,


    def __init__(self, name=''):
          super().__init__(name)

      def imm_src0():
          pass
     def genInstrAsm(self, f):
          instr = """
          auto inst = std::make_shared<{{instr_name}}>({{opcode}});
 
  """
          asm = Template("{" + instr +
  """
          inst->kp = {{kp}}
          code.push_back(instr) }
  """)
          f.write(asm.render(""))
 
      def genInstrDef(self, visit_type, f):
          instr_field = """
  struct {{instr_name}} {
    union {
""
 
  #------------------------------
  class InstrVALU_1_OP(InstrValu):
      class OpcodeEnum(Enum):
          V_MOV_B32                  = 0x140
     def __init__(self, name=''):
          super().__init__(name)
          self.field = [];
          #self.field = InstrFieldStruct("salu_1op")
          #child_union = InstrFieldUnion("")
          #child_struct = InstrFieldStruct("")

          #child_union.addChild(InstrFieldUint("imm_src0"), 32)
          #child_union.addChild(child_struct)

          #self.field.addChild(InstrFieldUnion("uion"))
          #self.fields["opcode"] = InstrFieldStruct("imm_src0", 32)
          #self.fields["opcode"] = InstrField("opcode", 10)

    def getInputDataType(self):
          pass
          #if (self.opcode > )
 
      def genInstrAsm(self, f):
          instr = """
          auto inst = std::make_shared<{{instr_name}}>({{opcode}});
 
  """
          asm = Template("{" + instr +
  """
          inst->kp = {{kp}}
          code.push_back(instr) }
  """)
          f.write(asm.render(instr_name=__class__.__name__))
 
 
      def genInstrDef(self, visit_type, f):
          instr_field = """
  struct {{instr_name}} {
    union {
};
  """
          instr = """
          std::make_shared<{{instr_name}}>({{opcode}}, )
 
  """
          if visit_type == "instr_field":
              tpl = Template(instr_field)
              f.write(tpl.render(instr_name=__class__.__name__))
          elif visit_type == "opcode_enum":
              for op in self.OpcodeEnum:
                  f.write("{} = {}".format(op.name, hex(op.value)))
          elif visit_type == "instr":
              tpl = Template(instr)
              pass

 lass InstrVALU_2_OP(InstrValu):
      class OpcodeEnum(Enum):
          OPCODE_ADD_U16                  = 0x200
   def __init__(self, name=''):
          super().__init__(name)

      def genInstrDef(self, visit_type, f):
          instr_field = """
  struct {{instr_name}} {
    union {
};
  """
          instr = """
          std::make_shared<{{instr_name}}>({{opcode}}, )
 
  """
 
 lass InstrVALU_3_OP(InstrValu):
      class OpcodeEnum(Enum):
          OPCODE_MADL_U16                 = 0x180
          OPCODE_MADL_I16                 = 0x181
          OPCODE_FMA_F16                  = 0x182
          OPCODE_FMA_BF16                 = 0x183
          OPCODE_MADH_U16                 = 0x184
          OPCODE_MADH_I16                 = 0x185
          OPCODE_FMA_F16X2                = 0x186
          OPCODE_FMA_BF16X2               = 0x187
          OPCODE_MADL_U32_U24             = 0x188
          OPCODE_MADL_I32_I24             = 0x189

    def __init__(self, name=''):
          super().__init__(name)

      def genInstrDef(self, visit_type, f):
          instr_field = """
  struct {{instr_name}} {
    union {
};
  """
          instr = """
          std::make_shared<{{instr_name}}>({{opcode}}, )
 
  """

 lass InstrSALU_1_OP(InstrSalu):
      class OpcodeEnum(Enum):
          OPCODE_S_MOV_B32                = 0x60
          OPCODE_S_NOT_B32                = 0x61
     def __init__(self, name=''):
          super().__init__(name)

      def genInstrDef(self, visit_type, f):
          instr_field = """
  struct {{instr_name}} {
    union {
      uint64_t imm_src0       : 32;
      struct {
        uint64_t rsd1           : 10;
        uint64_t lop_lut           : 4;
        uint64_t rsd0           : 18;
      };
    };
    uint64_t hint           : 5;
    uint64_t imm            : 1;
    uint64_t src0           : 8;
    uint64_t dest           : 8;
    uint64_t opcode         : 10;
  };
  """
          instr = """
          std::make_shared<{{instr_name}}>({{opcode}}, )
 
  """
          if visit_type == "instr_field":
              tpl = Template(instr_field)
              f.write(tpl.render(instr_name=__class__.__name__))
          elif visit_type == "opcode_enum":
              for op in self.OpcodeEnum:
                  f.write("{} = {}".format(op.name, hex(op.value)))
          elif visit_type == "instr":
              pass
 
 
