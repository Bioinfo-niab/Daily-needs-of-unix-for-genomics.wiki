### There are several ways to do these task. Here, i used easiest and simplest approach, and focused to develop thinking for data processing instead of advance and compact use of commands.

**1. Fastq to fasta**
```
cat Sample_75.fq|grep "@SIM" -A 1|sed 's/--//'|sed '/^$/d'|sed 's/^@/>/'

cat Sample_75.fq |sed -n '1~4s/^@/>/p;2~4p'

```

**2. Counting of fastq reads **
```
cat Sample_75.fq | grep -c "^@SIM"
cat Sample_75.fq | echo $((`wc -l`/4))
```
**3. To count base pairs in single , multiple and gizp (.fastq/.fastq.gz) files**
```
cat Sample_75.fq |paste - - - - | cut -f 2 | tr -d '\n' | wc -c
cat *.fq |paste - - - - | cut -f 2 | tr -d '\n' | wc -c
zcat *.fq.gz | paste - - - - | cut -f 2 | tr -d '\n' | wc -c 
Note: zcat command is used to read zipped file
```
**4. Splitting of fasta sequence file**
```
cat Sample_75.fa|sed '/^$/d'|paste - -|split -l 3000  (splitting of file by number of lines)
split -n 2 -d Sample_75.fa Sample75_ (splitting of file by size)
```
**5. Subset generation of fasta and fastq files**
```
cat Sample_75.fq|paste - - - -|sed -n '1,1000p'|sed 's/\t/\n/g'
cat Sample_75.fq|paste - - - -|sed -n '2000,3000p'|sed 's/\t/\n/g'
cat Sample_75.fa|paste - - |sed -n '119,189p'|sed 's/\t/\n/g
```
**6.Random dataset generation for fastq and fasta file**
```
cat Sample_75.fq|paste - - - -|shuf -n 1000|sed 's/\t/\n/g'
cat Sample_75.fa|paste - - |shuf -n 1000|sed 's/\t/\n/g'
```
**7. Extraction of gene sequence of interest from genome file**
```
cat Sample_75.fa|paste - - |shuf -n 30|cut -f 1 >Rand_ids
cat Sample_75.fa|paste - - |grep -f Rand_ids|sed 's/\t/\n/'
cat Sample_75.fq|paste - - - - |grep -f Rand_ids|sed 's/\t/\n/g'
```
**8.Renaming of 10 files**
```
touch file_1.fq file_2.fq file_3.fq file_4.fq file_5.fq file_6.fq file_7.fq file_8.fq file_9.fq file_10.fq
ls *.fq |grep fq >ori_name
ls *.fq|sed 's/file/PAC_File/' >new_name
paste -d ' ' ori_name new_name |sed 's/^/mv /' >rename.sh
bash rename.sh
```

**9. Extraction of first three bases from each sequences**
```
cat Sample_75.fa|grep -v \>|cut -b 1-3|sort|uniq -c|sort -k1 -n
```
**10. Creation of non redundant dataset**
```
cat Sample_75.fa|paste - - |sort|uniq 
```